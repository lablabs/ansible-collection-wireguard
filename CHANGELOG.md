# Changelog

## 1.0.0

### Added

- Custom client config options, global and per peer: `wireguard_client_interface_options`, `wireguard_client_peer_options`, `client_interface_options`, `client_peer_options`.
- Input validation (`meta/argument_specs.yml`), client options that repeat an option in another case (`persistentkeepalive` and `PersistentKeepalive`) are rejected.
- Ubuntu 24.04+ support (no `wireguard-dkms`), Ubuntu 26.04 in tests.
- Rocky Linux 9 and 10 support and tests.
- Molecule verification of client configs, `ansible-lint` and build workflows, Renovate.

### Fixed

- Numeric peer names (e.g. `"007"`, or an unquoted `42`) keep their per-peer client options.
- Molecule workflow paths.
- Files with keys are no longer world readable: the server `.netdev` is `root:systemd-network` `0640`, the client configs and the keys restored with `wireguard_restore_serverkeys_dir` are `0600` (they were `0644`).
- The preshared key is no longer printed in the Ansible output, not even with `-v` or `--diff`.
- Public key pre-check uses a boolean condition.
- `wireguard_packages` set by the user is used again, the distribution files no longer override it (they did on Ubuntu 24.04+ and Rocky Linux).
- `systemd-networkd` is enabled and started (it stayed off on Rocky Linux, so `wg0` was missing after a reboot).
- On Rocky Linux the WireGuard port is opened and masquerade of `wireguard_address` is enabled in firewalld (permanent), so they survive a reboot. `iptables-services` is not used there, because it conflicts with firewalld. Ubuntu keeps iptables-persistent.
- `fail2ban` install on Rocky Linux (EPEL is enabled in `playbooks/security.yml`).
- MASQUERADE uses the default route interface unless `wireguard_out_interface` is set (an altname such as `ens5` never matched).

### Changed

- **BREAKING:** unknown keys in `wireguard_peers` items are rejected, `keepalive` must be an integer (`0` disables it).
- **BREAKING:** `devsec.hardening` 8.7.0 → 10.6.0, `ssh_permit_tunnel` must be a quoted string (`"yes"` / `"no"`).
- The default of `wireguard_packages` depends on the distribution (`wireguard-tools` on Ubuntu 24.04+ and Rocky Linux 9+, `wireguard-dkms` on Ubuntu 20.04 and 22.04).
- The built collection no longer contains development files (`build_ignore`).
- Tests run on ansible-core 2.18, CI actions pinned, tooling modernised.

- **BREAKING:** `playbooks/wireguard.yml` enables and starts `firewalld` on Rocky Linux, so every port that the `public` zone does not allow (only `ssh`, `cockpit`, `dhcpv6-client` and `51820/udp`) is blocked, e.g. a listener on port 9100. Open other ports in `firewalld` yourself.
- **BREAKING:** on Rocky Linux the masquerade is a `firewalld` rich rule limited to `wireguard_address`, and `wireguard_out_interface` has no effect there (Ubuntu uses it).

### Removed

- Ubuntu 20.04 from CI (the role still supports it, it is just not tested).
- **BREAKING:** CentOS 7 and Ubuntu 18.04 from the supported platforms.
- **BREAKING:** Rocky Linux 8 is not supported (it was not tested and its Python 3.6 does not work with ansible-core 2.17 and later).
- **BREAKING:** only Ubuntu and Rocky Linux 9+ are supported, the role fails on AlmaLinux, RHEL, CentOS Stream and Oracle Linux (it has files for Rocky Linux only).
- **BREAKING:** Debian is not supported (its files are removed). The Debian packages the role installed (`linux-headers-generic`, `wireguard-dkms`) do not exist there.
