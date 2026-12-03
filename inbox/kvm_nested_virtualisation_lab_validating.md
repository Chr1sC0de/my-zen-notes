# Testing Nested KVM Using the Existing Development VM

## Goal

Reuse the existing development VM to run another VM inside it. There is no need
to create a separate outer lab VM or duplicate the existing setup guides.

```text
Physical host — existing Pop!_OS KVM host (L0)
└── Outer VM — existing development environment (L1)
    └── Nested VM — created using the same setup guide (L2)
```

`dev` and `dev-test` are simply naming choices, not different configurations.
This document uses **`dev` throughout**, matching the source guides. You may
choose `dev-test` instead and use that name consistently for the VM being
provisioned.

Both layers can have a VM named `dev`: they belong to separate libvirt
instances. Identical disk paths also refer to different files on each layer's
filesystem, provided you have not shared those storage directories between
layers.

This is nested virtualisation, not a container setup. The procedure remains a
plan and has not been validated end to end.

## 1. Reuse the Existing Guides

- [GPU-passthrough setup](kvm_setup_with_gpu_passthrough_not_validated.md):
  reference for the existing development environment. Do not repeat GPU setup or
  change its GPU assignment.
- [No-GPU setup](kvm_setup_no_gpu_passthrough_validating.md): use its
  provisioning procedure for the nested VM. Only the nested-specific checks and
  resource adjustments are described here.

Both guides describe an Ubuntu Server guest with user `cmamon`. Inspect the
actual existing VM rather than assuming every documented setting is active.

### Where Commands Run

| Task                                                             | Run commands on |
| ---------------------------------------------------------------- | --------------- |
| Inspect the existing VM's CPU configuration                      | Physical host   |
| Install the nested hypervisor and provision/manage the nested VM | Outer VM        |
| Validate the new guest OS, mounts and applications               | Nested VM       |

When following the no-GPU guide for the nested installation, its **host** is our
**outer VM**, and its **guest** is our **nested VM**.

With `dev` used at both levels:

- `ssh dev` from the physical host connects to the outer VM.
- `ssh dev` from the outer VM connects to the nested VM, once its local SSH
  configuration is set up.
- `virsh --connect qemu:///system ... dev` on the physical host manages the
  outer VM; the same command inside the outer VM manages the nested VM.

> Names, shell prompts and `qemu:///system` may be identical at both layers.
> Before destructive operations, verify the SSH connection, IP addresses and VM
> disk inventory. `hostname` alone is not enough. Use clearly labelled terminal
> tabs and do not share the host's libvirt storage with the guest.

Reusing an Ubuntu Server outer VM tests nested KVM on that OS. It does not
reproduce a fresh Pop!\_OS installation or validate GPU passthrough.

## 2. Check and Protect the Outer VM

### Confirm CPU Support — Physical Host

Your i7-4770K has four physical cores, eight logical CPUs, VT-x (`vmx`) and EPT.
You have already confirmed nested KVM is enabled on the physical host:

```bash
cat /sys/module/kvm_intel/parameters/nested
# Y
```

Inspect the existing outer VM on the **physical host**:

```bash
virsh --connect qemu:///system dominfo dev
virsh --connect qemu:///system dumpxml dev
virsh --connect qemu:///system domblklist dev --details
virsh --connect qemu:///system net-dumpxml default
```

Both setup guides specify CPU host passthrough. Verify the actual CPU XML has
`mode='host-passthrough'`. If it needs changing, save your work, back up the
configuration and schedule a full shutdown/start of the outer VM. Do not
recreate it or change IOMMU, VFIO or GPU settings.

### Back Up and Check Capacity

Back up important projects and configuration before adding a hypervisor to your
development environment. For a full VM backup, follow the GPU guide's backup
guidance: include both disks, domain XML and UEFI NVRAM. Copy disk images only
while the VM is stopped, or use a supported coordinated live backup.

Connect from the physical host:

```bash
ssh dev
```

Inside the **outer VM**, inspect resources and existing mounts:

```bash
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
findmnt /home
df -h / /home
```

Recommended starting sizes for the **nested VM**:

| Resource    | Allocation |
| ----------- | ---------: |
| vCPUs       |          2 |
| Memory      |      4 GiB |
| System disk |     32 GiB |
| Data disk   |     40 GiB |

The reference outer VM has 6 vCPUs, 16 GiB RAM and 64-GiB/500-GiB disks. Leave
room for its existing development workloads. The nested VM's RAM comes from the
outer VM's memory allocation.

**Check free root space carefully:** a 32-GiB nested system image, installation
ISO and existing software may be tight on a 64-GiB outer system disk. Sparse
images grow over time. Monitor free space both inside the outer VM and on the
physical host. Filling either can disrupt development work.

Do not repartition or format the outer VM's existing disks.

## 3. Install KVM Inside the Outer VM

The physical host's KVM installation does not supply hypervisor packages inside
its guest. Run these commands **inside the outer VM**, matching no-GPU section
2.1:

```bash
sudo apt update
# note: qemu-system-x86 will be used inside the VM
sudo apt install -y \
  qemu-system-x86 \
  qemu-utils \
  libvirt-daemon-system \
  libvirt-clients \
  virt-manager \
  virtinst \
  ovmf \
  swtpm \
  cpu-checker \
  cloud-image-utils \
  openssl \
  curl

sudo apt install -y openssh-client neovim
```

These provide QEMU/KVM, libvirt, provisioning tools, UEFI firmware and
`cloud-localds`. `swtpm` matches the source package list; no TPM is configured
for this test. `virt-manager` is included for consistency, but a desktop is not
required: use `virt-install` and `virsh` over SSH. Substitute your preferred
editor for `nvim` if needed.

The outer VM already accepts SSH connections; there is no need to repeat its
SSH-server setup.

Add your current user to the required groups:

```bash
sudo usermod -aG libvirt,kvm "$USER"
```

Disconnect and reconnect to the **outer VM** to refresh group membership. Then
check:

```bash
groups
virsh --connect qemu:///system list --all
grep -Eo 'vmx|svm' /proc/cpuinfo | sort -u
ls -l /dev/kvm
kvm-ok
```

If `groups` still doesn't show `libvirt` inside herdr, its long-lived
session may still have the group list from before `usermod`. Start a subshell
with the `libvirt` group so `virsh` can access the system libvirt socket
without `sudo`, then rerun the `virsh` check there:

```bash
newgrp libvirt
```

Expect `vmx` and `KVM acceleration can be used`. **Stop if acceleration is
unavailable inside the outer VM.** Check its CPU configuration before
proceeding.

If libvirt cannot connect, inspect its services:

```bash
systemctl status libvirtd.service libvirtd.socket
```

Some distributions use modular services such as `virtqemud` instead. Resolve
service and permission errors before provisioning.

## 4. Keep the Networks Separate

The two libvirt networks must not overlap each other, your LAN, VPN or other
networks used by the outer VM.

| Network                  | Example subnet     |
| ------------------------ | ------------------ |
| Physical host → outer VM | `192.168.122.0/24` |
| Outer VM → nested VM     | `192.168.123.0/24` |

Inside the **outer VM**, inspect its libvirt network:

```bash
virsh --connect qemu:///system net-list --all
virsh --connect qemu:///system net-dumpxml default
ip route
```

Example `ip route` output with separate upstream and nested networks:

```text
default via 192.168.122.1 dev enp1s0 proto dhcp src 192.168.122.168 metric 100
192.168.122.0/24 dev enp1s0 proto kernel scope link src 192.168.122.168 metric 100
192.168.122.1 dev enp1s0 proto dhcp scope link src 192.168.122.168 metric 100
192.168.123.0/24 dev virbr0 proto kernel scope link src 192.168.123.1 linkdown
```

Here, `enp1s0` connects the outer VM to the upstream `192.168.122.0/24`
network; `virbr0` provides the nested VMs' gateway at `192.168.123.1` on
`192.168.123.0/24`. These subnets do not overlap. `linkdown` on `virbr0` is
normal when no running guests are attached and does not, by itself, mean the
libvirt network is inactive. Check its state with `net-list --all` above.
If `default` is active and these subnets do not overlap any LAN or VPN routes,
skip the stop/edit/start steps below; no network restart is needed.

For a newly installed inner hypervisor with no dependent VMs, change its
`default` network if it overlaps the physical host's network:

1. If active, stop the network **inside the outer VM**:

   ```bash
   virsh --connect qemu:///system net-destroy default
   ```

2. Edit its persistent definition:

   ```bash
   virsh --connect qemu:///system net-edit default
   ```

3. Change the gateway and DHCP range together, preserving the rest of the XML:

   ```xml
   <ip address='192.168.123.1' netmask='255.255.255.0'>
     <dhcp>
       <range start='192.168.123.2' end='192.168.123.254'/>
     </dhcp>
   </ip>
   ```

4. Start it and enable automatic startup:

   ```bash
   virsh --connect qemu:///system net-start default
   virsh --connect qemu:///system net-autostart default
   ```

If the network is missing or already serves other VMs, resolve that separately
rather than replacing it blindly. Do not restart or redefine the physical host's
working network.

Double NAT is sufficient for downloads and SSH from the outer VM to the nested
VM. Direct access from the physical host requires routing or an SSH jump host
and is not needed for the initial test.

## 5. Follow the No-GPU Provisioning Guide

Follow sections 3–7 of the
[no-GPU guide](kvm_setup_no_gpu_passthrough_validating.md) **inside the outer
VM**. Reuse its names and paths; no mandatory `dev-test` substitutions are
needed.

Apply only these resource overrides to its `virt-install` command:

| Source setting        | Nested VM setting |
| --------------------- | ----------------- |
| `--memory 16384`      | `--memory 4096`   |
| `--vcpus 6`           | `--vcpus 2`       |
| System disk `size=64` | `size=32`         |
| Data disk `size=500`  | `size=40`         |

Keep its hostname `dev`, user `cmamon`, metadata, disk serials `dev-os` and
`dev-data`, timezone, Q35/UEFI, VirtIO devices and guest-agent channel. Use the
no-GPU YAML and its matching serial-based disk options together, not the GPU
guide's path-based disk matching or `--hostdev` arguments.

If you choose another name, such as `dev-test`, consistently adapt its domain
name, hostname, metadata, storage directories and SSH alias/configuration. That
is a naming choice only; the provisioning procedure is the same.

### Storage

Create the source guide's image and infrastructure directories **inside the
outer VM**:

```text
/var/lib/libvirt/images/dev/
/home/libvirt/images/dev/
/opt/libvirt/images/dev/autoinstall/
```

These must be new, dedicated nested-VM files, not shared mounts of the physical
host's identically named directories. Inspect existing contents before creating
images; do not overwrite or reuse unrelated images.

Apply section 3.5's directory ownership and permissions, and verify backing
mounts with `findmnt -T`. Reuse the outer VM's existing root and `/home`
filesystems; do not format them. Only the nested virtual disks are partitioned
by the nested installer.

Use `/var/lib/libvirt/images/iso` inside the outer VM for installation media.
Confirm the specified Ubuntu release is available and verify its checksum. If
using another release, update all ISO references consistently.

### SSH Credentials

Follow the no-GPU guide's key setup **inside the outer VM**. Its default key
path is `~/.ssh/id_ed25519`; the GPU guide uses `~/.ssh/id_ed25519_dev` instead.
Do not overwrite an existing key. Either deliberately reuse an appropriate
existing public key or generate a new key at an unused path and update all
public-key, `ssh -i`, `IdentityFile` and permission references together.

Do not copy the physical host's private key into the outer VM. Preserve any
existing SSH configuration. If its `Host dev` alias already points elsewhere,
choose a non-conflicting local alias rather than replacing it blindly.

When using the source key-generation command, omit the trailing backslash on its
final `-f` line. A backslash tells the shell the command continues.

### Installation

For new nested images, choose **Wipe Both Virtual Disks** in section 5.5.
**Attach Without Wiping** is for a later reinstall with an existing formatted
data disk; it still wipes the nested system disk.

Generate the seed ISO using section 5.8, including ownership and permissions.
The autoinstall installs SSH and `qemu-guest-agent` in the nested VM; the nested
VM does not need its own hypervisor packages.

Provision with section 6.1 and the smaller resource settings. Monitor from the
**outer VM**:

```bash
sudo virsh --connect qemu:///system console dev
```

Disconnect with `Ctrl + ]`. Follow section 7 to discover the nested IP and
configure SSH on the outer VM. Any DHCP reservation belongs to the outer VM's
libvirt network, not the physical host's network.

## 6. Validate the Nested VM

Follow no-GPU section 10, observing its host/guest labels and the layer mapping
in section 1 above:

- [ ] Autoinstall completes without unexpected prompts.
- [ ] The nested VM boots with UEFI.
- [ ] It has 2 vCPUs and approximately 4 GiB RAM.
- [ ] Its 32-GiB system disk contains EFI and root partitions.
- [ ] Its 40-GiB data disk is mounted at `/home`.
- [ ] SSH from the outer VM to the nested VM works.
- [ ] SSH password authentication is disabled.
- [ ] The guest agent responds to libvirt inside the outer VM.
- [ ] Seed media is ejected and the nested VM boots again without it.
- [ ] Existing development projects and services in the outer VM still work.

Keep installer logs from `/var/log/installer/` inside the nested guest if
installation fails. Check free storage on both hypervisor layers.

## 7. Test Data Preservation

After fresh installation passes:

1. Inside the **nested VM**, create a file under `/home` and record its checksum
   and numeric ownership outside that VM.
2. From the **outer VM**, shut down the nested VM and confirm it is stopped.
3. Back up the nested data image while stopped.
4. From the **outer VM**, remove only the nested domain definition and NVRAM
   using no-GPU section 12.4. Retain its images.
5. Use **Attach Without Wiping** from section 5.5. Keep the same user,
   credentials, metadata, image paths and disk serials.
6. Regenerate the seed ISO, including permissions.
7. Recreate the nested VM using the same data image and smaller resource sizes.
8. Verify the file checksum, ownership and user access after installation.

Verify any changed SSH host key before updating the appropriate known-hosts
entry. Never apply these reinstall steps to the outer VM on the physical host.

## 8. Optional Ghostty and Waypipe Tests

The outer VM is Ubuntu Server in the source guides. Do not assume it has a
Wayland desktop because it has a passed-through GPU. The nested KVM test does
not require a desktop.

For Ghostty, use no-GPU section 8 only if the machine exporting the terminfo has
the `xterm-ghostty` definition. The destination must be the nested VM; preserve
unrelated shell settings.

If the **outer VM** already has a working Wayland desktop, run from a terminal
in that desktop, with its local `ssh dev` configured for the nested VM:

```bash
echo "$XDG_SESSION_TYPE"
echo "$WAYLAND_DISPLAY"
sudo apt update
sudo apt install -y waypipe
ssh -t dev 'sudo apt update && sudo apt install -y waypipe weston'
waypipe --version
ssh dev 'waypipe --version'
waypipe --no-gpu ssh dev weston-terminal
```

The session must be Wayland with an accessible display socket. The window
appears on the outer desktop; the application runs inside the nested VM.

If the outer VM is headless, defer this test or separately configure forwarding
from the nested VM to the physical host through an SSH jump host. Direct access
from the physical host needs a distinct SSH alias for the nested destination,
even if both VM hostnames are `dev`, plus suitable authentication. A normal SSH
terminal into the outer VM does not provide a Wayland compositor.

Leave existing GPU drivers, VFIO settings and compute workloads unchanged. This
procedure does not test passing a GPU through two layers.

## 9. Clean Up Only the Nested VM

Follow no-GPU section 12 **from inside the outer VM**, not from the physical
host. Before deleting anything, verify your terminal's layer and inspect:

```bash
printf 'SSH connection: %s\n' "$SSH_CONNECTION"
ip -br address
sudo virsh --connect qemu:///system domblklist dev --details
sudo virsh --connect qemu:///system dumpxml dev
```

Compare the connection and addresses with the known outer VM. Confirm the
managed VM has the expected small nested disks and resource allocation. If
anything is uncertain, stop rather than relying on the name `dev`.

Only remove the nested images and infrastructure files **on the outer VM's
filesystem**. Inspect contents and delete explicitly identified files as in the
source guide. Retain shared installation media and unrelated SSH settings. If
credentials or configuration are reused, do not delete them during cleanup.

> `virsh undefine dev` inside the outer VM targets the nested VM. The same
> command on the physical host targets your existing development VM. The name is
> identical; the execution layer is what matters.

Do not uninstall libvirt, revert GPU binding or restore an entire outer-VM
backup merely to clean up the nested VM. Restoring the outer backup would also
roll back development work made since that backup.
