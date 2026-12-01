# Wireguard Server Ansible Collection

[![Molecule test](https://github.com/lablabs/ansible-collection-wireguard/actions/workflows/molecule.yaml/badge.svg)](https://github.com/lablabs/ansible-collection-wireguard/actions/workflows/molecule.yaml)
[![ansible-lint](https://github.com/lablabs/ansible-collection-wireguard/actions/workflows/lint.yml/badge.svg)](https://github.com/lablabs/ansible-collection-wireguard/actions/workflows/lint.yml)

[<img src="https://lablabs.io/static/ll-logo.png" width=350px>](https://lablabs.io/)

Wireguard VPN Server Ansible Collection.

This collection will:

1. Prepare data disk and mount it to the defined mountpoint (playbook name `disk`)
2. Run SSH and Linux OS hardening tasks  (playbook name `security`)
3. Install and configure fail2ban (playbook name `security`)
4. Install and configure wireguard (playbook name `wireguard`)

## Supported (tested) Linux Distributions

- Ubuntu 26.04 LTS
- Ubuntu 24.04 LTS
- Ubuntu 22.04 LTS
- Rocky Linux 10
- Rocky Linux 9

Other distributions are not supported, the role stops with an error. This includes the other Enterprise Linux distributions (AlmaLinux, RHEL, CentOS Stream, Oracle Linux) and Debian.

### Eventually supported but not tested

- Ubuntu 20.04 LTS (end of standard support)
- Rocky Linux 8 is not tested: its stock Python 3.6 is too old for `ansible-core` 2.18, and the `dnf` module needs system Python bindings, so a newer Python does not help. It may work with `ansible-core` 2.16 or older.

## How to run Ansible playbooks from this collection

Requires `ansible-core` 2.11 or newer (see `meta/runtime.yml`; CI currently tests with the `ansible` 11.x package, i.e. `ansible-core` 2.18) and the `ansible.utils`, `ansible.posix` and `community.general` collections (included in the `ansible` package).

First make sure your future destination host is up and running and you have an access to SSH Private Key file.
Prepare the Python prerequisites for Ansible Roles in this Collection:

```bash
pip install -r requirements.txt
```

Run Ansible to configure the [Wireguard](https://www.wireguard.com/) server:

```bash
ansible-playbook lablabs.wireguard.disk -i <inventory> --private-key <private key file>
ansible-playbook lablabs.wireguard.security -i <inventory> --private-key <private key file>
ansible-playbook lablabs.wireguard.wireguard -i <inventory> --private-key <private key file>
```

By default all 3 playbooks target `all` hosts in the inventory. You can target specific host or group by using variable `target`:

```bash
ansible-playbook lablabs.wireguard.wireguard -e target=wireguard -i <inventory> --private-key <private key file>
```

You may want to create a playbook to run all 3 playbooks in one run:

```yaml
- name: Prepare Data disk
  import_playbook: lablabs.wireguard.disk
  tags: disk

- name: Run Security hardening
  import_playbook: lablabs.wireguard.security
  tags: security

- name: Install and configure Wireguard
  import_playbook: lablabs.wireguard.wireguard
  tags: wireguard
```

## Custom client config options

Extra options can be written into the generated client configs, globally and per peer. Options for the `[Interface]` and `[Peer]` sections are kept apart:

```yaml
wireguard_client_interface_options:   # [Interface]
  MTU: 1380
  DNS: [10.224.0.2, 1.1.1.1]
wireguard_client_peer_options: {}     # [Peer]

wireguard_peers:
  - name: user1
    allowed_ip: 10.213.213.2
    publickey: "..."
    client_interface_options:         # per peer, wins over the global value
      DNS: 10.0.0.53
      MTU: null                       # null drops the option for this peer
```

Lists are joined by `, `. See the [role README](roles/wireguard/README.md) for the full variable reference. Inputs are validated by `roles/wireguard/meta/argument_specs.yml`, so unknown keys in `wireguard_peers` items are rejected (supported: `name`, `allowed_ip`, `publickey`, `keepalive`, `client_interface_options`, `client_peer_options`) and `keepalive` must be an integer (`0` disables it).

## Ansible Roles in this collection

[Wireguard README](roles/wireguard/README.md)

## Development

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt

pre-commit run -a     # yamllint and other hooks
ansible-lint          # same as the ansible-lint workflow, config in .ansible-lint
molecule test         # needs Docker; select the OS with e.g. `image=ubuntu2204 molecule test`
```

Build the collection locally with `ansible-galaxy collection build`. Files that do not belong in the package are listed in `build_ignore` in `galaxy.yml`.

Development tools in `requirements-dev.txt` are pinned and updated by Renovate (`renovate.json`).

## License

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

See [LICENSE](LICENSE) for full details.

    Licensed to the Apache Software Foundation (ASF) under one
    or more contributor license agreements.  See the NOTICE file
    distributed with this work for additional information
    regarding copyright ownership.  The ASF licenses this file
    to you under the Apache License, Version 2.0 (the
    "License"); you may not use this file except in compliance
    with the License.  You may obtain a copy of the License at

      https://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing,
    software distributed under the License is distributed on an
    "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
    KIND, either express or implied.  See the License for the
    specific language governing permissions and limitations
    under the License.

## Author Information

Created in 2021 by [Labyrinth Labs](https://www.lablabs.io/)
