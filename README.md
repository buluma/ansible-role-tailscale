# Ansible role tailscale

Install Tailscale from its stable APT repository using a repository-scoped signing key and enable and start `tailscaled`. The role supports Debian 12 and 13 and Ubuntu 22.04 and 24.04 with systemd, Ansible Core 2.19 or newer, and gathered host facts.

## Package and service only

```yaml
- hosts: servers
  roles:
    - role: buluma.tailscale
```

## Enroll a host

```yaml
- hosts: servers
  roles:
    - role: buluma.tailscale
      tailscale_enroll: true
      tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
      tailscale_hostname: server-01
      tailscale_tags:
        - tag:server
```

Keep the key in Ansible Vault or another secret source. Enrollment requires OpenSSH with sudo and module pipelining, which the role enables for enrollment. Use sudo without a TTY requirement and leave remote module file retention disabled. The enrollment task reads the key from standard input and suppresses its output.

Enrollment runs only when Tailscale reports `NeedsLogin`. Enrolled hosts, stopped hosts and hosts awaiting approval are left as they are. The optional hostname and tags apply at initial enrollment. An empty hostname uses the system hostname and an empty tag list makes no explicit tag request. The role disables route acceptance, subnet and exit-node advertisement, and Tailscale SSH for new enrollments.

Create the auth key in the intended tailnet. Tailnet administrators manage key scope and expiry, tag ownership, device approval, and access rules. A tagged key can assign tags independently of the role's settings.
