# [Ansible role tailscale](#ansible-role-tailscale)

Install Tailscale and optionally enroll the host in a tailnet.

|GitHub|Issues|Pull Requests|Version|Downloads|
|------|------|-------------|-------|---------|
|[![github](https://github.com/buluma/ansible-role-tailscale/actions/workflows/molecule.yml/badge.svg)](https://github.com/buluma/ansible-role-tailscale/actions/workflows/molecule.yml)|[![Issues](https://img.shields.io/github/issues/buluma/ansible-role-tailscale.svg)](https://github.com/buluma/ansible-role-tailscale/issues/)|[![PullRequests](https://img.shields.io/github/issues-pr-closed-raw/buluma/ansible-role-tailscale.svg)](https://github.com/buluma/ansible-role-tailscale/pulls/)|[![Version](https://img.shields.io/github/release/buluma/ansible-role-tailscale.svg)](https://github.com/buluma/ansible-role-tailscale/releases/)|[![Ansible Role](https://img.shields.io/ansible/role/d/buluma/tailscale)](https://galaxy.ansible.com/ui/standalone/roles/buluma/tailscale/documentation)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/buluma/ansible-role-tailscale/blob/master/molecule/default/converge.yml). The Molecule workflow runs this scenario.

```yaml
---
- name: Converge tailscale
  hosts: all
  become: true
  roles:
    - role: ansible-role-tailscale
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/buluma/ansible-role-tailscale/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare Molecule host
  hosts: all
  become: true
  gather_facts: false
  roles:
    - role: buluma.bootstrap
```

## Usage

Install Tailscale from its signed stable APT or RPM repository and enable and start `tailscaled`. The role supports Debian 12 and 13, Ubuntu 22.04, 24.04, and 26.04, Rocky Linux, AlmaLinux, and Fedora with systemd, Ansible Core 2.19 or newer, and gathered host facts. Rocky Linux and AlmaLinux use the same upstream RPM repository as Fedora.

### Package and service only

```yaml
- hosts: servers
  roles:
    - role: buluma.tailscale
```

### Enroll a host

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

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/buluma/ansible-role-tailscale/blob/master/defaults/main.yml):

```yaml
---
tailscale_enroll: false
tailscale_auth_key: ""
tailscale_hostname: ""
tailscale_tags: []
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/buluma/ansible-role-tailscale/blob/master/requirements.txt).

## [State of used roles](#state-of-used-roles)

The following roles are used to prepare a system. You can prepare your system in another way.

| Requirement | GitHub |
|-------------|--------|
|[buluma.bootstrap](https://galaxy.ansible.com/buluma/bootstrap)|[![Build Status GitHub](https://github.com/buluma/ansible-role-bootstrap/workflows/Ansible%20Molecule/badge.svg)](https://github.com/buluma/ansible-role-bootstrap/actions)|

## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://buluma.github.io/) for further information.

Here is an overview of related roles:

![dependencies](https://raw.githubusercontent.com/buluma/ansible-role-tailscale/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

The Molecule workflow targets these [container images](https://hub.docker.com/u/buluma):

|container|tags|
|---------|----|
|[EL](https://hub.docker.com/r/buluma/docker-molecule-images)|10, 9|
|[Fedora](https://hub.docker.com/r/buluma/docker-molecule-images)|44, 43|
|[Debian](https://hub.docker.com/r/buluma/docker-molecule-images)|all|
|[Ubuntu](https://hub.docker.com/r/buluma/docker-molecule-images)|all|

The minimum version of Ansible required is 2.19.

If you find issues, please register them on [GitHub](https://github.com/buluma/ansible-role-tailscale/issues).

## [License](#license)

[Apache-2.0](https://github.com/buluma/ansible-role-tailscale/blob/master/LICENSE).

## [Author Information](#author-information)

[buluma](https://buluma.github.io/)
