# MPanel KVM Edition (Ubuntu 24.04)

MPanel is a KVM/libvirt VM management starter using a shared public IPv4 address and unique SSH host ports.

## Included
- First administrator is created during `install.sh`.
- Admin can create customer accounts.
- Admin can provision Ubuntu 24.04 KVM guests and assign them to a customer.
- Customer sees only their assigned VMs.
- VM start, graceful shutdown, reboot and delete controls.
- Per-VM resource configuration (guardrails are deliberately below the 8 GB / 2-core / 50 GB host capacity).
- Ubuntu cloud images + cloud-init + per-VM Ed25519 SSH key.
- SSH command runner (one command per submission; not a full interactive terminal).
- Shared IP SSH port forwarding: host TCP 2200+ -> guest TCP 22 via iptables DNAT.
- Libvirt default NAT provides guest outbound internet access.

## Host requirements
- Dedicated Ubuntu 24.04 KVM VPS, root access.
- `/dev/kvm` character device and working hardware virtualization.
- systemd, libvirt/QEMU, `virsh`, `virt-install`, `cloud-localds`, `qemu-img`, iptables.
- Provider firewall allows TCP 3002 and TCP 2200-2999.
- Enough free RAM, CPU and disk. Do not allocate all host resources to guests.

## Install
```bash
unzip MPanel-KVM-Edition.zip
cd MPanel-KVM
sudo bash install.sh
```
The installer asks for admin name, admin email, admin password (minimum 12 characters), panel name and the host's public IPv4 address. The first admin account is created at that point.

Open `http://PUBLIC-IP:3002`. The installer binds the app to all interfaces for initial testing. For production, put it behind HTTPS and a reverse proxy before exposing the panel publicly.

## Guest networking
Guests attach to libvirt's `default` NAT network. Each guest gets a fixed DHCP lease in `192.168.122.0/24`. MPanel forwards a unique host TCP port (starting at 2200) to the guest's SSH port 22. For example `PUBLIC-IP:2200`.

## Important limitations / security
- This is a working starter/MVP, not a finished commercial hosting platform.
- The web process currently runs as root because it calls libvirt, qemu and iptables. A public multi-tenant panel should move privileged operations into a narrowly scoped helper/service and undergo a security review before use with real customers.
- The web command runner is one-shot SSH command execution, not an interactive browser PTY. SSHX session creation, VNC/serial console, snapshots, backups, billing, quotas enforcement at hypervisor level, email verification, 2FA, audit logging, and self-service VM creation are not included.
- Guest SSH keys are stored under `/var/lib/mpanel/keys` with root-only permissions. Protect host backups and the database.
- Host port forwarding is created with iptables at VM creation. Rules may need reapplication after firewall or host networking changes. This starter does not yet persist/reconcile forwarding rules after reboot.
- Deleting a VM permanently deletes its VM disk. Back up first.
- KVM passthrough on a VPS does not guarantee nested virtualization is usable; installer checks `/dev/kvm`, but VM creation can still fail if provider restrictions exist.
- VM provisioning downloads the official Ubuntu Noble cloud image on first VM creation.

## Troubleshooting
```bash
systemctl status mpanel --no-pager
journalctl -u mpanel -n 100 --no-pager
virsh list --all
virsh net-list --all
ls -l /dev/kvm
```
