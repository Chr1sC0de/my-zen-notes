# Testing KVM Inside a VM

<!-- TOC -->

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Goal](#goal)
- [1. Understand the Three Machines](#1-understand-the-three-machines)
- [2. Your CPU Is Suitable](#2-your-cpu-is-suitable)
- [3. Start With a Small Lab](#3-start-with-a-small-lab)
- [4. Create the Outer VM](#4-create-the-outer-vm)
- [5. Verify KVM Inside the Lab](#5-verify-kvm-inside-the-lab)
- [6. Use Different Network Subnets](#6-use-different-network-subnets)
- [7. Save a Clean Starting Point](#7-save-a-clean-starting-point)
- [8. Test a Fresh Installation](#8-test-a-fresh-installation)
- [9. Test Reinstallation Without Losing `/home`](#9-test-reinstallation-without-losing-home)
- [10. Test Waypipe Last](#10-test-waypipe-last)
- [11. Test Cleanup](#11-test-cleanup)
- [Next Steps](#next-steps)

<!-- /TOC -->

## Goal

Test the [no-GPU KVM setup guide](kvm_setup_no_gpu_passthrough_validating.md)
inside a disposable Pop!\_OS VM, alongside your existing development setup.

The physical host already has KVM configured. Use the
[GPU-passthrough development guide](kvm_setup_with_gpu_passthrough_not_validated.md)
as the reference for its existing libvirt connection, storage layout and SSH
conventions. Do not repeat host setup or change the existing development
environment just to create this lab.

Throughout this document, **the existing guide** means the no-GPU guide being
tested. The GPU-passthrough guide provides background for the existing host; its
GPU-specific procedures are not part of this test. Its filename also marks it as
not validated, so inspect the actual host rather than assuming every documented
setting is active.

This is called **nested virtualisation**: a virtual machine runs another virtual
machine.

This document is a setup plan and checklist. The nested lab has not yet been
validated.

### How the Three Documents Fit Together

| Document                                                                 | Role in this lab                                                                                                |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| [GPU-passthrough guide](kvm_setup_with_gpu_passthrough_not_validated.md) | Reference for the existing development environment. Reuse its host infrastructure; do not repeat its GPU setup. |
| [No-GPU guide](kvm_setup_no_gpu_passthrough_validating.md)               | Source of the inner VM's autoinstall, hardware, SSH, Waypipe and management instructions.                       |
| This lab guide                                                           | Adds nested-KVM checks, isolated outer storage, a separate inner subnet and smaller test resources.             |

Follow the no-GPU guide in this order, applying the lab adjustments below:

| No-GPU guide section          | Where to run it                           | Lab adjustment                                                                                |
| ----------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| 2. Host Configuration         | Inside `kvm-lab`                          | Install the inner hypervisor; use this document's section 6 to avoid overlapping NAT subnets. |
| 3. Storage Configuration      | Inside `kvm-lab`                          | Keep its paths, permissions and separate `/home`; use 32-GiB/40-GiB inner disks.              |
| 4. Installation Media         | Inside `kvm-lab`                          | Confirm ISO availability and verify its checksum.                                             |
| 5. Automated VM Provisioning  | Inside `kvm-lab`                          | Use the no-GPU YAML, fresh lab credentials and the correct wipe/preserve variant.             |
| 6. Create the VM              | Inside `kvm-lab`                          | Change only CPU, RAM and disk capacities as listed in section 8 below. Keep disk serials.     |
| 7. Network and SSH            | Inside `kvm-lab`                          | The `dev` alias and any DHCP reservation refer to the inner VM and inner network.             |
| 8. Ghostty                    | Lab terminal and inner guest, as labelled | Optional: test only if using Ghostty in the lab with its terminfo installed locally.          |
| 9. Waypipe                    | Lab desktop and inner guest, as labelled  | Install it on both layers and use `--no-gpu`; the lab desktop must support Wayland.           |
| 10. Validation                | Lab/inner guest, as labelled              | Expect 2 vCPUs, 4 GiB RAM and 32-GiB/40-GiB disks, not the original sizes.                    |
| 11–12. Management and Removal | Inside `kvm-lab`                          | Manage only the inner `dev`; never apply its removal commands to the physical host.           |

The source guides remain separate configurations, not interchangeable command
sets. Documentation alignment does not mean the installation or preservation
behaviour has been tested.

## 1. Understand the Three Machines

```text
Physical PC — your existing Pop!_OS KVM host
├── dev — existing development VM; leave unchanged
└── kvm-lab — new, disposable Pop!_OS VM
    └── dev — separate test VM, registered only inside kvm-lab
```

- **Physical PC (L0):** creates and runs `kvm-lab`.
- **Lab VM (L1):** acts as the host described in the existing guide.
- **Development VM (L2):** the guest created by following that guide.

When following the existing guide, run its **host commands inside `kvm-lab`**,
not on your physical PC. Run its **guest commands inside `dev`**.

> Before running a command that changes disks or removes a VM, check which
> machine your terminal is connected to. Use `hostname` if unsure. Both hosts
> use `qemu:///system`, but each has its own libvirt service: the URI alone does
> not tell you which `dev` you are managing.

### Keep Existing and Lab Resources Separate

Both source guides use `dev` as the VM name and hostname, with `cmamon` as the
Linux login user. A VM name is not a user account; retain your actual account
names if they differ.

| Resource             | Existing setup on physical PC — leave unchanged                                                   | New lab on physical PC                             |
| -------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Libvirt domain       | `dev`                                                                                             | `kvm-lab`                                          |
| System disk          | `/var/lib/libvirt/images/dev/system.qcow2`                                                        | `/var/lib/libvirt/images/kvm-lab/system.qcow2`     |
| Data disk            | `/home/libvirt/images/dev/storage.qcow2`                                                          | `/home/libvirt/images/kvm-lab/storage.qcow2`       |
| Infrastructure files | `/opt/libvirt/images/dev/`                                                                        | `/opt/libvirt/images/kvm-lab/`, if needed          |
| SSH alias/config     | `dev`, `~/.ssh/conf.d/dev.conf`                                                                   | `kvm-lab`, `~/.ssh/conf.d/kvm-lab.conf`, if needed |
| SSH private key      | GPU guide: `~/.ssh/id_ed25519_dev`; no-GPU guide: `~/.ssh/id_ed25519` — inspect actual SSH config | New `~/.ssh/id_ed25519_kvm_lab`, if needed         |
| Physical GPU         | Existing assignment, if configured                                                                | None                                               |

Create fresh lab disk images at the new paths. Never attach the existing
development disks to the lab, even temporarily. Use the reference guide's
directory-access checks for the new directories only; do not recursively change
ownership of shared storage.

Inside `kvm-lab`, the inner VM can use the no-GPU guide's original `dev` names
and paths because those files are on the lab's private virtual disks. Do not
share or mount the physical host's VM storage or SSH directory inside the lab.

## 2. Your CPU Is Suitable

Your physical PC has:

| Item                    | Value                    |
| ----------------------- | ------------------------ |
| CPU                     | Intel Core i7-4770K      |
| Physical cores          | 4                        |
| Logical CPUs            | 8, using Hyper-Threading |
| Hardware virtualisation | Intel VT-x (`vmx`)       |
| Extended Page Tables    | Supported (`ept`)        |
| Nested KVM              | Enabled (`Y`)            |

You already checked this on the physical PC:

```bash
cat /sys/module/kvm_intel/parameters/nested
```

Result:

```text
Y
```

**Yes: nested virtualisation is enabled in the host's Intel KVM module.** No
change to that setting is needed.

The next check is whether the lab VM receives the CPU features it needs. We will
verify that after creating it.

GPU passthrough and physical disk passthrough are not required.

## 3. Start With a Small Lab

Your CPU has four physical cores, not eight full cores. Start with modest
allocations so the physical desktop remains usable.

| Resource    | `kvm-lab` | `dev` inside the lab |
| ----------- | --------: | -------------------: |
| vCPUs       |         4 |                    2 |
| Memory      | 10–12 GiB |                4 GiB |
| System disk |   100 GiB |               32 GiB |
| Data disk   |    80 GiB |               40 GiB |

The inner VM's memory comes from the lab VM's memory. It is not an additional
allocation directly from the physical host.

These are provisional sizes. Check the physical PC before creating anything:

```bash
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,ROTA,MOUNTPOINTS

df -h /var/lib/libvirt/images /home
```

If `/var/lib/libvirt/images` does not exist yet, check the filesystem where you
intend to create it instead.

Leave enough RAM for your physical desktop, applications and any running
development VM. The reference setup allocates 16 GiB and 6 vCPUs to `dev`; do
not assume there is capacity to run that VM and this lab together. Check actual
usage first. If needed, arrange a graceful shutdown of the existing VM after
saving its work, or reduce the lab allocation. Do not resize or stop the
existing VM automatically.

The smaller lab tests installation and configuration, not the original guide's
exact 6-vCPU, 16-GiB, 64-GiB/500-GiB sizing.

## 4. Create the Outer VM

**Run this stage on the physical PC.**

Reuse the existing KVM installation and system libvirt connection. First inspect
them without changing anything:

```bash
virsh --connect qemu:///system list --all
virsh --connect qemu:///system net-list --all
virsh --connect qemu:///system domblklist dev --details
kvm-ok
```

If the existing domain has another name, substitute it for `dev` in the
inspection command. Record its disk paths so they cannot be mistaken for lab
disks.

Use Virtual Machine Manager (`virt-manager`) with `qemu:///system`. Do not
reinstall host packages, recreate the physical host's default network, change
group memberships unnecessarily, or repeat the reference guide's IOMMU/VFIO
setup. Resolve any failed checks separately before provisioning the lab.

1. Obtain the Pop!\_OS installation ISO for the version you want to test.
1. Create a VM named `kvm-lab` using that ISO.
1. Allocate 4 vCPUs and the RAM agreed above.
1. Create a fresh 100-GiB QCOW2 virtual system disk using VirtIO at
   `/var/lib/libvirt/images/kvm-lab/system.qcow2`.
1. Select **Customize configuration before install**.
1. Set the CPU mode to **host-passthrough**. Depending on the virt-manager
   version, this may appear as copying the host CPU configuration; verify the
   actual XML mode.
1. Use Q35 and UEFI to match both source guides. If unavailable, resolve
   firmware/package support before continuing.
1. Add a fresh 80-GiB QCOW2 VirtIO virtual data disk at
   `/home/libvirt/images/kvm-lab/storage.qcow2`.
1. Use NAT networking and a virtual display. Do not attach physical disks or PCI
   devices.
1. Install Pop!\_OS with hostname `kvm-lab`.

You can check the CPU configuration from the physical PC:

```bash
virsh --connect qemu:///system dumpxml kvm-lab
```

Look for:

```xml
<cpu mode='host-passthrough' ...>
```

If you change the CPU configuration later, fully shut down and start the lab VM
to apply it.

### Give the Lab Its Own `/home`

The existing guide assumes the host has a separate disk mounted at `/home`.
Reproduce that arrangement inside `kvm-lab`:

- Install the lab operating system on its first virtual disk.
- Format the second virtual disk as ext4 and mount it at `/home`.
- Prefer configuring this during installation, using custom partitioning if
  supported.
- If configuring it after installation, plan the home-directory migration
  separately. Do not simply mount an empty filesystem over an active `/home`.

These are disposable virtual disks, not your physical PC's disks. Verify their
sizes before formatting anything.

After installation, check inside `kvm-lab`:

```bash
hostname
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
findmnt /home
```

The root and home filesystems should resolve to different virtual disks.

The paths above follow both source guides: the outer system image is SSD-backed
and the outer data image is HDD-backed when the physical host's `/home` is on
its HDD. Verify this using `findmnt -T` on the new directories. If you
intentionally place both outer images on the SSD instead, change the outer
data-image path consistently; still give the lab a separate virtual disk mounted
at `/home`. Nested virtual disks are not a useful measure of real-world storage
performance.

## 5. Verify KVM Inside the Lab

**Run this stage inside `kvm-lab`.**

Unlike the physical PC, this new Pop!\_OS guest still needs its own KVM
installation. Follow section 2 of the no-GPU guide **inside `kvm-lab`** to
install packages and configure user permissions. Log out and back in after
changing group membership. Existing host packages and permissions are not
inherited by a guest.

Then run:

```bash
grep -Eo 'vmx|svm' /proc/cpuinfo | sort -u
ls -l /dev/kvm
kvm-ok
```

For this Intel CPU, expect `vmx` and a working `/dev/kvm` device.

The important result is:

```text
KVM acceleration can be used
```

**Stop here if this check fails.** Check the outer VM's CPU mode and host KVM
configuration rather than proceeding with slow software emulation.

## 6. Use Different Network Subnets

Both levels of libvirt may create a network named `default` using the same
subnet. Avoid that overlap.

Example:

| Network                 | Subnet             |
| ----------------------- | ------------------ |
| Physical PC → `kvm-lab` | `192.168.122.0/24` |
| `kvm-lab` → `dev`       | `192.168.123.0/24` |

Check the physical PC's network first:

```bash
virsh --connect qemu:///system net-dumpxml default
```

Then, **inside `kvm-lab`**, inspect its network:

```bash
sudo virsh --connect qemu:///system net-dumpxml default
```

If they overlap, change the lab's network before creating `dev`. Also avoid your
LAN and VPN subnets.

For a fresh lab with no running inner VMs:

1. If the lab's `default` network is active, stop it:

   ```bash
   sudo virsh --connect qemu:///system net-destroy default
   ```

1. Edit its persistent configuration:

   ```bash
   sudo virsh --connect qemu:///system net-edit default
   ```

1. Update the IP address and DHCP range together. For the example subnet, the
   relevant section would be:

   ```xml
   <ip address='192.168.123.1' netmask='255.255.255.0'>
     <dhcp>
       <range start='192.168.123.2' end='192.168.123.254'/>
     </dhcp>
   </ip>
   ```

   Preserve the rest of the network configuration. Adapt any existing
   reservations if present.

1. Start the network and enable automatic startup:

   ```bash
   sudo virsh --connect qemu:///system net-start default
   sudo virsh --connect qemu:///system net-autostart default
   ```

> Run these network changes inside the lab only. Stopping a network on the
> physical host could disconnect other VMs.

The inner VM will use double NAT for internet access. That is fine for package
downloads and SSH from the lab VM. Direct access from the physical PC to the
inner VM requires additional routing or an SSH jump host; it is not needed for
the initial test.

## 7. Save a Clean Starting Point

Before installing `dev`:

1. Shut down `kvm-lab` cleanly.
1. Back up both of its virtual disks.
1. Retain its libvirt XML and UEFI NVRAM state as well.
1. Start the lab again.

Use a coordinated backup or snapshot method that includes both disks. Do not
copy live QCOW2 files while a VM is writing to them.

This gives you a clean state to restore if testing goes wrong. Sparse images
consume space as they grow; monitor physical disk space as well as free space
inside the lab.

## 8. Test a Fresh Installation

**Run the existing guide inside `kvm-lab`.**

Make these deliberate adjustments for the small lab:

| Existing guide setting  | Lab setting     |
| ----------------------- | --------------- |
| `--memory 16384`        | `--memory 4096` |
| `--vcpus 6`             | `--vcpus 2`     |
| System disk `size=64`   | `size=32`       |
| Storage disk `size=500` | `size=40`       |

Keep disk serials `dev-os` and `dev-data` unchanged: the autoinstall
configuration uses them to identify the disks.

Keep the remaining no-GPU settings unchanged: hostname `dev`, user `cmamon`,
`Australia/Melbourne` timezone, Q35, UEFI, host-passthrough CPU mode, VirtIO
disks/network, SPICE/VirtIO display and the QEMU guest-agent channel. The inner
guest still uses a 1-GiB EFI partition, ext4 root and `/home`, and disabled
swap.

Use section 3.5 for storage-directory access and section 5.8 for seed-ISO
permissions. The no-GPU autoinstall installs `qemu-guest-agent`; Waypipe is
installed later in section 9, unlike the GPU guide's larger initial package
list.

Before downloading installation media, confirm the exact Ubuntu release in the
existing guide is available. If using another available release, update all ISO
references consistently for the test.

Use a disposable lab password and generate a new SSH key **inside `kvm-lab`**,
following the no-GPU guide's `~/.ssh/id_ed25519` convention. Use its `.pub` file
in autoinstall and the matching private-key path in `ssh -i`, `IdentityFile` and
permission commands. Do not overwrite a key if that path already exists; choose
a dedicated filename and update all those references together.

The GPU guide uses `~/.ssh/id_ed25519_dev` instead. That difference is
intentional between the source guides; this lab follows the no-GPU naming to
avoid unnecessary substitutions. Never copy either physical-host private key
into the lab.

For key generation, ensure the final `-f ~/.ssh/id_ed25519` line has no trailing
backslash; a backslash means the shell expects the command to continue.

Keep the physical host's existing `dev` SSH alias and key untouched. `ssh dev`
on the physical PC reaches the existing development VM; `ssh dev` inside
`kvm-lab` should reach the inner test VM.

Do not mix the two guides' provisioning configurations: the GPU guide identifies
disks by `/dev/vda` and `/dev/vdb`, whereas the no-GPU guide uses serials and
provides a preservation variant. Use the no-GPU YAML and matching `virt-install`
command together for this test.

### Choose the Correct Storage Configuration

For new, empty virtual disks, select:

**Wipe Both Virtual Disks**

Do not use **Attach Without Wiping** for the first installation. That option
requires an existing partitioned and formatted data disk.

Also note: **Attach Without Wiping still wipes the system disk. It only
preserves the data disk.**

### Check the Result

- [ ] Autoinstall completes without unexpected prompts.
- [ ] `dev` boots from its system disk using UEFI.
- [ ] `/` and `/home` are on different inner virtual disks.
- [ ] The inner VM sees 2 vCPUs and approximately 4 GiB RAM.
- [ ] SSH from `kvm-lab` to `dev` works.
- [ ] SSH password authentication is disabled.
- [ ] The QEMU guest agent responds.
- [ ] Seed media can be ejected after installation.
- [ ] `dev` boots successfully again without the seed media.

If installation fails, inspect the installer console and logs in
`/var/log/installer/` before resetting the lab.

## 9. Test Reinstallation Without Losing `/home`

Only attempt this after the fresh installation passes.

1. Inside `dev`, create a test file:

   ```bash
   printf 'Keep this file across reinstallations.\n' > ~/preservation-test.txt
   sha256sum ~/preservation-test.txt
   id
   ls -ln ~/preservation-test.txt
   ```

1. Record the checksum and numeric user/group ownership outside the inner VM.

1. Shut down `dev`.

1. Back up its data disk while it is stopped.

1. Remove the inner VM definition, retaining `storage.qcow2`. Do not run the
   guide's disk deletion commands.

1. Select **Attach Without Wiping** from no-GPU section 5.5, retain the same
   user and SSH public key, and regenerate the seed ISO using section 5.8,
   including its ownership and permission steps.

1. Recreate `dev` using the same existing data-disk path and serial. Retain the
   lab's 2-vCPU, 4-GiB, 32-GiB/40-GiB overrides when reusing section 6.1; do not
   revert to the source guide's larger sizes.

1. Verify that the test file survives with the same checksum and that the user
   can access it.

If the SSH host key changes, verify the new identity before updating known-hosts
entries.

This test validates the data-preservation configuration separately from the
fresh-install configuration.

## 10. Test Waypipe Last

First get installation, storage and SSH working. Then test graphical
applications.

This lab does not validate GPU passthrough, GPU drivers, CUDA or ROCm. Leave any
physical-host VFIO configuration and existing GPU assignment unchanged. Do not
copy the GPU guide's `--hostdev` arguments into either lab VM. Nested KVM
support does not establish that IOMMU or PCI passthrough is supported or
working.

For the closest match to the existing guide:

- Use a working Wayland desktop inside `kvm-lab`.
- Install Waypipe in `kvm-lab` and `dev`.
- Install the test application in `dev`.
- Launch the application from a terminal inside the lab's desktop.

Check inside the lab desktop:

```bash
echo "$XDG_SESSION_TYPE"
echo "$WAYLAND_DISPLAY"
```

The session type should be `wayland`, with a valid Wayland display available. A
virtual display alone does not guarantee a Wayland session.

Then follow the existing guide and run:

```bash
waypipe --no-gpu ssh dev weston-terminal
```

The application runs inside `dev`, but its window appears on the `kvm-lab`
desktop.

If your selected Pop!\_OS version/session does not provide Wayland in the lab,
defer this test or plan forwarding directly to the physical host. That
alternative would not validate the lab desktop's Wayland setup.

## 11. Test Cleanup

Run the no-GPU guide's removal procedure **inside `kvm-lab`**.

> Never run its `undefine dev`, disk deletion or SSH cleanup commands on the
> physical PC: they could remove the existing development environment. Removing
> the outer lab later is a separate operation targeting only `kvm-lab` and its
> verified dedicated files. Do not use the GPU guide's GPU-rebinding or
> VFIO-reversion steps to clean up this GPU-free lab.

Check that:

- The inner `dev` domain is removed.
- Only the intended inner disk images are deleted.
- `kvm-lab` still works.
- Nothing outside the lab was changed by the inner cleanup.

Restore the clean starting point and repeat the fresh installation when you want
to test repeatability.

## Next Steps

Already confirmed:

- [x] Physical host already has a KVM development setup (reported existing;
  inspect before use).
- [x] CPU supports VT-x and EPT.
- [x] Nested KVM is enabled on the physical host.

Still to do:

- [ ] Inspect existing domains, networks and development-disk paths without
  changing them.
- [ ] Check physical RAM and free storage, accounting for the existing
  development VM.
- [ ] Reserve separate `kvm-lab` disk paths and optional SSH configuration.
- [ ] Choose the Pop!\_OS version for the lab.
- [ ] Confirm a usable Ubuntu Server ISO.
- [ ] Create `kvm-lab` with host-passthrough CPU mode.
- [ ] Verify KVM acceleration inside it.
- [ ] Configure separate network subnets.
- [ ] Back up the clean lab.
- [ ] Test fresh installation, preservation, Waypipe and cleanup in that order.
