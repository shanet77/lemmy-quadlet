# lemmy-quadlet

Run a [Lemmy](https://join-lemmy.org) instance as rootless Podman quadlets managed by systemd and setup is done via Ansible
It follows the same workflow as [lemmy-ansible](https://github.com/LemmyNet/lemmy-ansible): copy an inventory, edit one `vars.yml`, run a playbook

## Requirements

**On your machine:** Ansible (`ansible-core` 2.16 or newer) and the Podman collection:

```sh
pipx install ansible-core
ansible-galaxy collection install -r requirements.yml
```

**On the server:**

- A Linux host running systemd, where the distribution ships **Podman 5.0 or newer** (Debian 13, Ubuntu 25.04+, Fedora 40+, RHEL/Alma/Rocky 10), with Python 3 and SSH access as root or as a sudoer. The playbook installs podman, nftables and acl itself.
- About 2 GB of RAM. The postgres tuning in `roles/lemmy/templates/quadlet/lemmy-postgres.container.j2` assumes roughly that.
- A DNS record for your domain that points at the host.
- A reverse proxy that terminates TLS: Caddy, nginx, HAProxy or similar. The role doesn't manage certificates, so it fits alongside whatever already serves ports 80 and 443. It writes ready-made example configs for you.

## Quick start

1. Create your repo from this template and clone it to your machine.

2. Create the inventory, replacing `lemmy.example.com` with your domain:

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

   Add `--ask-become-pass` if your sudo user needs a password. This installs packages, creates the `lemmy` user, installs the egress firewall, installs the quadlets, generates secrets, pulls images and starts everything. Reruns are safe, and apply changes.

4. Point your reverse proxy at Lemmy. Configs for your domain are written to `build/<host>/edge/`:

   - `build/<host>/edge/Caddyfile`
   - `build/<host>/edge/nginx.conf`

5. Log in as `lemmy_admin_user`. The playbook ends by printing the command that shows the generated password:

   ```sh
   sudo -iu lemmy podman secret inspect --showsecret --format '{{.SecretData}}' lemmy-admin-password
   ```

   Change it after your first login.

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

**`socket`** (default): the internal Caddy listens on a Unix socket at `lemmy_socket_dir/proxy.sock`, and doesn't open a TCP port. Use it with any reverse proxy that can talk to a Unix socket upstream like Caddy, nginx and HAProxy. If your reverse proxy runs in a container, mount `lemmy_socket_dir` into it.

**`port`**: the internal Caddy is published on `lemmy_http_bind`. Use it when your proxy can't use a Unix socket, like Traefik, or runs on another machine. In this mode the proxy container also joins the egress network, which it needs in order to publish a port. The egress firewall still applies.

### Upgrading Lemmy

1. Set `lemmy_version` in `vars.yml`.
2. Run `ansible-playbook playbooks/site.yml` or push to `main`.

## Uninstall

```sh
ansible-playbook playbooks/backup.yml
ansible-playbook playbooks/uninstall.yml -e lemmy_uninstall_confirm=<domain>
```

This deletes the `lemmy` user and its home directory, which holds the database, images and backups. Copy `~lemmy/backups` somewhere else first if you want to keep them.
