# lemmy-quadlet

Run a [Lemmy](https://join-lemmy.org) instance as rootless Podman quadlets managed by systemd. There's no Docker daemon and no root-owned containers, and Ansible does the setup.

It follows the same workflow as [lemmy-ansible](https://github.com/LemmyNet/lemmy-ansible): copy an inventory, edit one `vars.yml`, run a playbook from your own machine. The difference is the target: a single host running plain systemd units with a stricter security posture, behind the reverse proxy you already have.

## What you get

```
                  ┌──────────────── user "lemmy" (rootless podman) ────────────────┐
 your reverse     │                                                                 │
 proxy (TLS) ───► │  lemmy-proxy (caddy) ──┬──► lemmy-ui                            │
 unix socket      │                        └──► lemmy ──┬──► postgres               │
 or 127.0.0.1     │                                     ├──► pict-rs                │
                  │                                     └──► internet (federation)  │
                  └─────────────────────────────────────────────────────────────────┘
```

- **Rootless.** Everything runs under a dedicated, password-locked `lemmy` user with lingering enabled, so the containers start at boot without a login.
- **Two networks.** postgres, pict-rs, lemmy-ui and the proxy sit on an `Internal=true` network with no route out. Only the `lemmy` backend joins the `lemmy-egress` network, because it has to federate.
- **Egress firewall.** An nftables table rejects any traffic from the `lemmy` user to loopback, RFC 1918, CGNAT/Tailscale, link-local and cloud metadata addresses, plus anything you add. A malicious federated instance can't use Lemmy's outbound fetches to probe your LAN or host. Federation to the public internet still works.
- **Hardened containers.** Read-only root filesystems, `no-new-privileges` and every capability dropped wherever the image allows it.
- **No secrets in git.** The database password, pict-rs API key and initial admin password are generated on the server and stored as Podman secrets owned by `lemmy`. Your inventory holds no secrets and is safe to commit.
- **Backups before upgrades.** Changing an image tag triggers a `pg_dump` and a pict-rs volume export before the new version starts.
- **Optional CI/CD.** A GitHub Actions workflow lints and validates every change (ansible-lint, quadlet dry run, `caddy validate`, `nft -c`) and can deploy on push to `main`.

## Requirements

**On your machine:** Ansible (`ansible-core` 2.16 or newer) and the Podman collection:

```sh
pipx install ansible-core
ansible-galaxy collection install -r requirements.yml
```

**On the server:**

- A Linux host running systemd, where the distribution ships **Podman 5.0 or newer** (Debian 13, Ubuntu 25.04+, Fedora 40+, RHEL/Alma/Rocky 10), with Python 3 and SSH access as root or as a user with sudo. The playbook installs podman, nftables and acl itself.
- About 2 GB of RAM. The postgres tuning in `roles/lemmy/templates/quadlet/lemmy-postgres.container.j2` assumes roughly that.
- A DNS record for your domain that points at the host.
- A reverse proxy that terminates TLS: Caddy, nginx, HAProxy or similar. The role doesn't manage certificates, so it fits alongside whatever already serves ports 80 and 443. It writes ready-made example configs for you.

## Quick start

1. **Create your repo** from this template (the *Use this template* button on GitHub) and clone it to your machine.

2. **Create the inventory**, replacing `lemmy.example.com` with your domain:

   ```sh
   mkdir -p inventory/host_vars/lemmy.example.com
   cp examples/hosts inventory/hosts
   cp examples/vars.yml inventory/host_vars/lemmy.example.com/vars.yml
   ```

   Edit `inventory/hosts` so the host line is your domain. If you SSH in as a sudo user rather than root, change `ansible_user` too.

   Edit `vars.yml`. At minimum, set `lemmy_domain`. See [Configuration](#configuration) for the rest.

3. **Install:**

   ```sh
   ansible-playbook playbooks/site.yml
   ```

   Add `--ask-become-pass` if your sudo user needs a password. This installs packages, creates the `lemmy` user, installs the egress firewall, installs the quadlets, generates secrets, pulls images and starts everything. Running it again is safe, and that's how you apply changes.

4. **Point your reverse proxy** at Lemmy. Configs for your domain are written to `build/<host>/edge/`:

   - `build/<host>/edge/Caddyfile`
   - `build/<host>/edge/nginx.conf`

5. **Log in** as `lemmy_admin_user`. The playbook ends by printing the command that shows the generated password:

   ```sh
   sudo -iu lemmy podman secret inspect --showsecret --format '{{.SecretData}}' lemmy-admin-password
   ```

   Change it after your first login.

6. **Check the firewall** (optional, recommended):

   ```sh
   ansible-playbook playbooks/test-egress.yml
   ```

## Configuration

Settings go in `inventory/host_vars/<host>/vars.yml`. The defaults are in `roles/lemmy/defaults/main.yml`, and the playbooks reject wrong types or values before they change anything.

| Variable | Default | Description |
| --- | --- | --- |
| `lemmy_domain` | the inventory host name | Public hostname of the instance. **It can't be changed after federation starts.** |
| `lemmy_site_name` | the domain | Initial site name, up to 20 characters. You can change it later in the admin UI. |
| `lemmy_admin_user` | `admin` | Username of the first admin account, created on first start. |
| `lemmy_user` | `lemmy` | Unix user that owns the containers. |
| `lemmy_proxy_mode` | `socket` | How your reverse proxy reaches Lemmy: `socket` or `port`. See below. |
| `lemmy_socket_dir` | `/srv/lemmy-socket` | Socket mode: directory that holds `proxy.sock`. |
| `lemmy_http_bind` | `127.0.0.1:8536` | Port mode: host address and port to publish on. |
| `lemmy_dns_resolver` | `127.0.0.53` | IPv4 resolver the `lemmy` user may reach on port 53. Keep the default with systemd-resolved; otherwise use the resolver in `/etc/resolv.conf`. |
| `lemmy_egress_block_v4` | `[]` | Extra IPv4 addresses or CIDRs to block. **Add your server's public IP** so containers can't reach host services through it. |
| `lemmy_egress_block_v6` | `[]` | The same for IPv6. Add your server's public IPv6 address if it has one. |
| `lemmy_deploy_ssh_keys` | `[]` | Public keys allowed to SSH in as `lemmy` for CI/CD. The role manages `~lemmy/.ssh/authorized_keys` and removes it when this is empty. |
| `lemmy_backup_keep` | `5` | Number of backups to keep. `0` keeps all of them. |
| `lemmy_version` | `1.0.0-beta.3` | Tag for both the `lemmy` and `lemmy-ui` images. |
| `lemmy_image`, `lemmy_ui_image`, `lemmy_pictrs_image`, `lemmy_postgres_image`, `lemmy_caddy_image` | see defaults | Full image references, if you need to override one. |

### Proxy modes

**`socket`** (default, recommended): the internal Caddy listens on a Unix socket at `lemmy_socket_dir/proxy.sock`, and no TCP port is opened at all. Use it with any reverse proxy that can talk to a Unix socket upstream: Caddy, nginx and HAProxy all can. If your reverse proxy runs in a container, mount `lemmy_socket_dir` into it.

**`port`**: the internal Caddy is published on `lemmy_http_bind`. Use it when your proxy can't use a Unix socket (Traefik, for example) or runs on another machine. In this mode the proxy container also joins the egress network, which it needs in order to publish a port. The egress firewall still applies.

## Day-to-day

| Task | Command |
| --- | --- |
| Apply changes | `ansible-playbook playbooks/site.yml` |
| Preview the rendered files | `ansible-playbook playbooks/render.yml`, then look in `build/<host>/` |
| Back up | `ansible-playbook playbooks/backup.yml` |
| Restore | `ansible-playbook playbooks/restore.yml -e lemmy_restore_from=<timestamp>` |
| Test the firewall | `ansible-playbook playbooks/test-egress.yml` |
| Uninstall | `ansible-playbook playbooks/uninstall.yml -e lemmy_uninstall_confirm=<domain>` |

### Upgrading Lemmy

1. Read the [Lemmy release notes](https://github.com/LemmyNet/lemmy/releases). The backend runs database migrations on startup, and some releases need manual steps.
2. Set `lemmy_version` in `vars.yml`.
3. Run `ansible-playbook playbooks/site.yml` or push to `main`.

A backup is taken automatically whenever an image changes. pict-rs, postgres and Caddy upgrade the same way through their `*_image` variables. A **major postgres upgrade** (for example 18 to 19) needs a dump and restore, not just a tag change.

### Logs and status

```sh
sudo -iu lemmy
systemctl --user status 'lemmy*'
journalctl --user -u lemmy -f
podman ps
```

### Backups

The backup playbook writes `lemmy.dump` (a `pg_dump -Fc` of the database), `pictrs-data.tar` (the image store) and `images.txt` to `~lemmy/backups/<timestamp>/`. pict-rs is stopped briefly while its volume is exported. Copy the backups off the server: a backup on the same disk isn't a backup.

Restoring stops everything except postgres, runs `pg_restore --clean`, imports the pict-rs volume and starts the stack again.

## CI/CD (optional)

`.github/workflows/ci.yml` lints the role and validates both proxy modes on every push and pull request. Commit your `inventory/` so CI checks your real settings. Without it, CI uses `examples/`.

To deploy on every push to `main` as well:

1. Generate a dedicated key pair, add the public key to `lemmy_deploy_ssh_keys`, rerun `ansible-playbook playbooks/site.yml` and commit `inventory/`.
2. Add repository **secrets**:
   - `DEPLOY_SSH_KEY`: the private key.
   - `DEPLOY_KNOWN_HOSTS`: the output of `ssh-keyscan <host>`, checked against the server's real host keys.
3. Add a repository **variable** `LEMMY_DEPLOY` set to `true`.

The deploy job runs `playbooks/deploy.yml`. It connects as `lemmy` itself, with no sudo at all, so it can only change the containers, never the host. It then polls `/nodeinfo/2.1` until the live version matches `lemmy_version`. Changes to the firewall, the socket directory or the deploy keys need `playbooks/site.yml` run from your machine.

## Layout

| Path | Purpose |
| --- | --- |
| `examples/` | Inventory and `vars.yml` to copy into `inventory/`. |
| `playbooks/site.yml` | Full install: host setup as root, then the containers as `lemmy`. |
| `playbooks/deploy.yml` | Containers only, connecting as `lemmy`. Used by CI. |
| `playbooks/backup.yml`, `restore.yml`, `test-egress.yml`, `uninstall.yml` | Operations. |
| `playbooks/render.yml` | Renders every template into `build/<host>/` on your machine without touching the server. |
| `roles/lemmy/defaults/main.yml` | Every setting and its default. |
| `roles/lemmy/meta/argument_specs.yml` | Types and allowed values for every setting. |
| `roles/lemmy/tasks/` | One file per playbook entry point, plus `validate.yml`. |
| `roles/lemmy/templates/quadlet/` | Quadlet units, installed to `~lemmy/.config/containers/systemd/`. |
| `roles/lemmy/templates/proxy/Caddyfile.j2` | Routing for the internal proxy: API, ActivityPub and writes go to `lemmy`, everything else to `lemmy-ui`. |
| `roles/lemmy/templates/lemmy/config.hjson.j2` | Backend config, rendered with the generated secrets. |
| `roles/lemmy/templates/root/` | nftables egress rules and the systemd unit that loads them. |
| `roles/lemmy/templates/edge/` | Edge reverse proxy examples, rendered for your domain. |

## Uninstall

```sh
ansible-playbook playbooks/backup.yml
ansible-playbook playbooks/uninstall.yml -e lemmy_uninstall_confirm=<domain>
```

This deletes the `lemmy` user and its home directory, which holds the database, images and backups. Copy `~lemmy/backups` somewhere else first if you want to keep them.
