# KVM Setup With GPU Passthrough (Not Validated)

This document describes the configuration of a virtualised development
environment using QEMU/KVM and libvirt on a Pop!\_OS host.

The development machine will utilise SSD-backed system storage, HDD-backed
development storage and a physical GPU through PCIe passthrough.

<!-- TOC -->

## Table of Contents

- [Host Setup](#host-setup)
- [GPU Passthrough Setup](#gpu-passthrough-setup)
- [VM Setup: SSD Boot and HDD Storage](#vm-setup-ssd-boot-and-hdd-storage)
- [Create the Development Machine](#create-the-development-machine)
- [Configure SSH Access](#configure-ssh-access)
- [Configure the Guest Operating System](#configure-the-guest-operating-system)
- [Configure the Guest GPU](#configure-the-guest-gpu)
- [Configure the Development Environment](#configure-the-development-environment)
- [Configure Waypipe](#configure-waypipe)
- [Manage the Development Machine](#manage-the-development-machine)
- [Delete the Development Machine](#delete-the-development-machine)
- [Troubleshooting](#troubleshooting)
- [References](#references)

<!-- /TOC -->

## Host Setup

### Install KVM Packages

Install the required virtualisation and infrastructure packages.

```bash
sudo apt update

sudo apt install -y \
  qemu-kvm \
  libvirt-daemon-system \
  libvirt-clients \
  virt-manager \
  virtinst \
  ovmf \
  swtpm \
  cpu-checker \
  cloud-image-utils \
  openssl \
  pciutils \
  curl
```

### Validate KVM Support

Check that hardware virtualisation is available.

```bash
kvm-ok
```

Validate the host's virtualisation capabilities.

```bash
sudo virt-host-validate qemu
```

### Configure User Permissions

Add the current user to the `libvirt` and `kvm` groups.

```bash
sudo usermod -aG libvirt,kvm "$USER"
```

Log out and back in for the group membership changes to take effect.

Validate the group membership.

```bash
groups
```

### Configure the Libvirt Connection

Configure the default libvirt connection to use the system-level QEMU instance.

Add the following to `~/.bashrc`.

```bash
export LIBVIRT_DEFAULT_URI=qemu:///system
```

Reload the shell configuration.

```bash
source ~/.bashrc
```

Validate the connection.

```bash
virsh uri
virsh list --all
```

The expected connection URI is:

```text
qemu:///system
```

### Configure the Virtual Network

Inspect the available virtual networks.

```bash
virsh net-list --all
```

If the default network is inactive, start it.

```bash
virsh net-start default
```

Configure the network to start automatically when the host boots.

```bash
virsh net-autostart default
```

The default libvirt network provides NAT-based networking, allowing virtual
machines to access the host network and internet.

## GPU Passthrough Setup

GPU passthrough allows a virtual machine to directly access a physical GPU using
PCIe passthrough and VFIO.

This allows the guest operating system to utilise native GPU drivers for
workloads such as:

- Hardware-accelerated graphics.
- CUDA development.
- ROCm development.
- Machine learning.
- Local LLM inference.
- GPU-accelerated applications.
- Scientific computing.
- Video encoding and decoding.

> [!IMPORTANT] PCIe passthrough assigns the physical GPU exclusively to the
> virtual machine while it is running.
>
> The host cannot simultaneously utilise the same GPU.
>
> It is recommended that the host uses integrated graphics or a separate
> physical GPU.

### Enable Hardware Virtualisation

Ensure the appropriate virtualisation features are enabled in the host's BIOS or
UEFI firmware.

| Intel | AMD | | --- | --- | | Intel VT-x | AMD-V / SVM | | Intel VT-d | AMD-Vi
/ IOMMU | | Above 4G Decoding | Above 4G Decoding |

If integrated graphics are available, configure them as the primary display
device where possible.

### Configure IOMMU

#### Identify the Host CPU

Determine whether the host uses an Intel or AMD processor.

```bash
lscpu | grep -E 'Vendor ID|Model name'
```

#### Configure Kernel Parameters

Pop!\_OS typically uses `systemd-boot` and `kernelstub` when installed in UEFI
mode.

Inspect the current boot configuration.

```bash
sudo bootctl status
sudo kernelstub -p
```

For an Intel-based host:

```bash
sudo kernelstub -a "intel_iommu=on iommu=pt"
```

For an AMD-based host:

```bash
sudo kernelstub -a "iommu=pt"
```

AMD IOMMU is normally enabled automatically when supported by the hardware and
enabled in the firmware.

If the host uses GRUB instead of systemd-boot, append the appropriate parameters
to `GRUB_CMDLINE_LINUX_DEFAULT` in:

```text
/etc/default/grub
```

Then regenerate the GRUB configuration.

```bash
sudo update-grub
```

Reboot the host.

```bash
sudo reboot
```

#### Validate IOMMU

Once the host has restarted, inspect the active kernel parameters.

```bash
cat /proc/cmdline
```

Inspect the kernel messages.

```bash
sudo dmesg | grep -Ei 'DMAR|IOMMU|AMD-Vi'
```

Validate that IOMMU groups have been created.

```bash
ls /sys/kernel/iommu_groups/
```

### Identify the Physical GPU

List the available graphics devices and their associated drivers.

```bash
lspci -Dnnk | grep -EA3 \
  'VGA compatible controller|3D controller|Display controller|Audio device'
```

An example GPU configuration may appear as follows.

```text
0000:01:00.0 VGA compatible controller: NVIDIA Corporation [...]
0000:01:00.1 Audio device: NVIDIA Corporation [...]
```

In this example, the GPU exposes two PCI functions.

| PCI Address | Description | | --- | --- | | `0000:01:00.0` | Graphics
controller | | `0000:01:00.1` | HDMI / DisplayPort audio controller |

Inspect all PCI functions associated with the GPU.

```bash
lspci -Dnn -s 0000:01:00
```

Some GPUs may expose additional functions, including USB controllers.

Replace the example PCI addresses throughout this document with those of the
actual GPU.

### Validate IOMMU Groups

IOMMU groups represent the hardware isolation boundaries available for PCIe
passthrough.

Inspect all IOMMU groups and their associated devices.

```bash
for group in /sys/kernel/iommu_groups/*; do
  echo "IOMMU Group ${group##*/}:"

  for device in "$group"/devices/*; do
    lspci -Dnn -s "${device##*/}"
  done

  echo
done
```

Alternatively, inspect the IOMMU group associated with the GPU.

```bash
ls -l \
  /sys/bus/pci/devices/0000:01:00.0/iommu_group/devices/
```

Inspect the audio controller's IOMMU group as well.

```bash
ls -l \
  /sys/bus/pci/devices/0000:01:00.1/iommu_group/devices/
```

> [!WARNING] Do not proceed if the GPU shares an IOMMU group with a storage
> controller, network controller or another endpoint device required by the
> host.
>
> Avoid using ACS override patches to artificially separate devices unless the
> associated isolation and security implications are understood.

### Configure VFIO Kernel Modules

VFIO provides userspace access to physical PCI devices with IOMMU-backed
isolation.

Configure the required kernel modules to load during startup.

```bash
sudo tee /etc/modules-load.d/vfio.conf > /dev/null <<'EOF'
vfio
vfio_pci
vfio_iommu_type1
EOF
```

Load the modules for the current session.

```bash
sudo modprobe vfio
sudo modprobe vfio_pci
sudo modprobe vfio_iommu_type1
```

Validate that the modules are available.

```bash
lsmod | grep vfio
```

### Configure GPU Binding

There are two approaches to binding a GPU to a virtual machine.

| Binding Method | Behaviour | | --- | --- | | Dynamic | GPU is detached when
the VM starts and reattached when it stops | | Permanent | GPU is reserved for
VFIO during host startup |

The development machine will use managed dynamic binding by default.

#### Dynamic GPU Binding

Libvirt can automatically detach a PCI device from its host driver when the
virtual machine starts and attempt to reattach it when the virtual machine
stops.

This is achieved through a managed PCI host device.

An example libvirt device configuration is shown below.

```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address
      domain='0x0000'
      bus='0x01'
      slot='0x00'
      function='0x0'/>
  </source>
</hostdev>
```

No permanent VFIO device binding is required for this approach.

However, the physical GPU must not be actively used by the host's desktop
environment or other applications when the VM starts.

Dynamic rebinding is hardware and driver dependent and is not guaranteed to
succeed on every GPU.

#### Permanent GPU Binding (Optional)

If the GPU is exclusively dedicated to the development machine, it may instead
be bound to VFIO during host startup.

Retrieve the GPU's vendor and device IDs.

```bash
lspci -nn -s 01:00.0
lspci -nn -s 01:00.1
```

Create the VFIO module configuration.

```bash
sudo nvim /etc/modprobe.d/vfio.conf
```

Add the following, replacing the example device IDs with the actual vendor and
device IDs.

```ini
options vfio-pci ids=10de:XXXX,10de:YYYY
```

The vendor ID `10de` corresponds to NVIDIA. AMD devices normally use vendor ID
`1002`.

Ensure the VFIO modules are included in the initial RAM filesystem.

```bash
sudo nvim /etc/initramfs-tools/modules
```

Append the following.

```text
vfio
vfio_pci
vfio_iommu_type1
```

Regenerate the initial RAM filesystem.

```bash
sudo update-initramfs -u -k all
```

Reboot the host.

```bash
sudo reboot
```

Validate the GPU binding.

```bash
lspci -nnk -s 01:00.0
lspci -nnk -s 01:00.1
```

The devices should report:

```text
Kernel driver in use: vfio-pci
```

If the native GPU driver still claims the device, additional early-binding
configuration may be required.

> [!WARNING] Binding devices using vendor and device IDs affects all devices
> with matching IDs.
>
> If the host has multiple identical GPUs, use a PCI-address-specific binding
> configuration instead.
>
> Do not bind the GPU required by the host's desktop environment.

## VM Setup: SSD Boot and HDD Storage

### Dev Machine

#### Machine Architecture

The development machine will run Ubuntu Server using QEMU/KVM and libvirt.

The machine will utilise both the SSD and HDD of the host, as well as a
dedicated physical GPU through PCIe passthrough.

The host operating system is Pop!\_OS. The physical HDD has been directly
mounted to `/home`.

```mermaid
flowchart TB
    subgraph Host["Physical Host - Pop!_OS"]
        CPU["Physical CPU"]
        RAM["Physical Memory"]

        SSD["Physical SSD"]
        HDD["Physical HDD"]
        HGPU["Host GPU / Integrated Graphics"]
        DGPU["Dedicated Physical GPU"]

        Desktop["Wayland Desktop"]

        SSD --> SystemImage["system.qcow2 - 64 GiB"]
        HDD --> StorageImage["storage.qcow2 - 500 GiB"]

        HGPU --> Desktop

        subgraph Hypervisor["QEMU / KVM / libvirt"]
            KVM["Hardware Virtualisation"]
            VFIO["VFIO / IOMMU"]
            Network["Default NAT Network"]
        end

        CPU --> KVM
        RAM --> KVM
        DGPU --> VFIO

        subgraph Guest["Development VM - Ubuntu Server"]
            VCPU["6 vCPUs"]
            VRAM["16 GiB RAM"]

            VDA["/dev/vda"]
            VDB["/dev/vdb"]

            EFI["/boot/efi"]
            Root["/"]
            Home["/home"]

            GPU["Physical GPU"]
            SSH["SSH Server"]
            Apps["Wayland Applications"]

            VDA --> EFI
            VDA --> Root
            VDB --> Home
            GPU --> Apps
        end

        KVM --> VCPU
        KVM --> VRAM

        SystemImage --> VDA
        StorageImage --> VDB

        VFIO --> GPU
        Network --> SSH

        Desktop <-->|SSH| SSH
        Apps -->|Waypipe over SSH| Desktop
    end
```

#### Machine Specifications

| Resource | Configuration | | --- | --- | | Name | `dev` | | Host operating
system | Pop!\_OS | | Guest operating system | Ubuntu 26.04.1 LTS | |
Architecture | AMD64 / x86-64 | | Hypervisor | QEMU/KVM | | Machine type | Q35 |
| Firmware | UEFI | | CPU | 6 vCPUs | | CPU mode | Host passthrough | | Memory |
16 GiB | | System storage | 64 GiB, SSD-backed | | Development storage | 500
GiB, HDD-backed | | Storage format | QCOW2 | | Filesystem | ext4 | | GPU |
Physical PCIe passthrough | | Virtual display | VirtIO / SPICE | | Network |
VirtIO, libvirt default NAT | | Remote access | SSH | | Graphical application
forwarding | Waypipe | | Installation | Ubuntu Autoinstall | | Swap | Disabled |

#### Storage Layout

The physical host stores the virtual machine's disk images on separate storage
devices.

| Host Storage | Path | | --- | --- | | SSD | `/var/lib/libvirt/images/iso` | |
SSD | `/var/lib/libvirt/images/dev` | | HDD | `/home/libvirt/images/dev` | |
Infrastructure configuration | `/opt/libvirt/images/dev` |

The virtual machine will see the disk images as two separate VirtIO block
devices.

```mermaid
flowchart LR
    subgraph Host["Host Storage"]
        SSD["SSD"]
        HDD["HDD mounted at /home"]

        SSD --> System["system.qcow2"]
        HDD --> Storage["storage.qcow2"]
    end

    subgraph Guest["Guest Storage"]
        VDA["/dev/vda - 64 GiB"]
        VDB["/dev/vdb - 500 GiB"]

        VDA --> EFI["/dev/vda1 - EFI - 1 GiB"]
        VDA --> Root["/dev/vda2 - ext4"]

        VDB --> Home["/dev/vdb1 - ext4"]

        EFI --> EFIMount["/boot/efi"]
        Root --> RootMount["/"]
        Home --> HomeMount["/home"]
    end

    System --> VDA
    Storage --> VDB
```

The guest's `/home` directory resides within the HDD-backed virtual disk. It
does not directly share the physical host's `/home` filesystem.

## Create the Development Machine

### Prepare the Storage Directories

Create the SSD-backed storage directories.

```bash
sudo mkdir -p /var/lib/libvirt/images/{iso,dev}
```

Create the HDD-backed storage directory.

```bash
sudo mkdir -p /home/libvirt/images/dev
```

Validate that the directories reside on the desired physical storage devices.

```bash
findmnt -T /var/lib/libvirt/images/iso
findmnt -T /var/lib/libvirt/images/dev
findmnt -T /home/libvirt/images/dev
```

Inspect the available storage capacity.

```bash
df -h \
  /var/lib/libvirt/images/dev \
  /home/libvirt/images/dev
```

QCOW2 disk images are normally allocated dynamically. Their physical size will
increase as data is written to the virtual disks.

Ensure sufficient physical storage remains available throughout the lifetime of
the VM.

### Download the Ubuntu Server ISO

As of November 2026, the selected Ubuntu Server release is Ubuntu 26.04.1 LTS,
codenamed Resolute Raccoon.

Download the installation ISO.

```bash
sudo curl --fail -LO \
  --output-dir /var/lib/libvirt/images/iso \
  https://releases.ubuntu.com/resolute/ubuntu-26.04.1-live-server-amd64.iso
```

Download the checksum file.

```bash
sudo curl --fail -LO \
  --output-dir /var/lib/libvirt/images/iso \
  https://releases.ubuntu.com/resolute/SHA256SUMS
```

Validate the downloaded ISO.

```bash
(
  cd /var/lib/libvirt/images/iso

  grep 'ubuntu-26.04.1-live-server-amd64.iso$' SHA256SUMS \
    | sha256sum --check
)
```

The checksum verifies the integrity of the downloaded file. For cryptographic
authenticity, verify the signed checksum file using Ubuntu's trusted
image-signing key.

### Configure Automated Installation

Ubuntu Autoinstall and cloud-init will be used to automate the installation of
the development machine.

The provisioning process uses the following files.

```text
/opt/libvirt/images/dev/
└── autoinstall/
    ├── user-data
    └── meta-data
```

These files will be packaged into a seed ISO and attached to the virtual machine
during installation.

```mermaid
flowchart LR
    UserData["user-data"]
    MetaData["meta-data"]

    UserData --> CloudLocalDS["cloud-localds"]
    MetaData --> CloudLocalDS

    CloudLocalDS --> Seed["seed.iso"]

    ISO["Ubuntu Server ISO"]

    Seed --> Installer["Ubuntu Autoinstall"]
    ISO --> Installer

    Installer --> VM["Configured Development VM"]

    VM --> SSH["SSH Access"]
    VM --> Storage["Configured Storage"]
    VM --> Agent["QEMU Guest Agent"]
```

#### Prepare the Infrastructure Configuration Directory

Create the infrastructure configuration directory.

```bash
sudo mkdir -p /opt/libvirt/images/dev/autoinstall

sudo chmod 700 \
  /opt/libvirt/images/dev/autoinstall
```

#### Generate an SSH Key

Generate a dedicated SSH key for the development machine.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

ssh-keygen -t ed25519 \
  -a 64 \
  -f ~/.ssh/id_ed25519_dev \
  -C "dev"
```

Retrieve the public key.

```bash
cat ~/.ssh/id_ed25519_dev.pub
```

The public key will be included in the automated installation configuration.

The private key must remain on the host.

#### Generate a Password Hash

Generate a SHA-512 password hash.

```bash
openssl passwd -6
```

Although password-based SSH authentication will be disabled, the password can
still be used for local authentication and privilege escalation through `sudo`.

#### Create the User Data

Create the `user-data` configuration file.

```bash
sudo nvim /opt/libvirt/images/dev/autoinstall/user-data
```

Paste the following configuration.

Replace:

- `REPLACE_WITH_PASSWORD_HASH` with the generated password hash.
- `REPLACE_WITH_SSH_PUBLIC_KEY` with the generated SSH public key.

```yaml
#cloud-config
autoinstall:
  version: 1

  # =====================================
  # System Configuration
  # =====================================

  locale: en_AU.UTF-8

  keyboard:
    layout: us

  timezone: Australia/Melbourne

  refresh-installer:
    update: false

  interactive-sections: []

  # =====================================
  # User Configuration
  # =====================================

  identity:
    hostname: dev
    realname: Development User
    username: cmamon
    password: 'REPLACE_WITH_PASSWORD_HASH'

  # =====================================
  # SSH Configuration
  # =====================================

  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - 'REPLACE_WITH_SSH_PUBLIC_KEY'

  # =====================================
  # Storage Configuration
  # =====================================

  storage:
    swap:
      size: 0

    config:

      # =====================================
      # SSD
      # Operating system and bootloader
      # =====================================

      - id: disk-ssd
        type: disk
        path: /dev/vda
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: false

      # EFI system partition - 1 GiB

      - id: partition-efi
        type: partition
        device: disk-ssd
        number: 1
        size: 1G
        flag: boot
        grub_device: true
        preserve: false

      - id: format-efi
        type: format
        volume: partition-efi
        fstype: fat32

      # Root partition - remaining SSD space

      - id: partition-root
        type: partition
        device: disk-ssd
        number: 2
        size: -1
        preserve: false

      - id: format-root
        type: format
        volume: partition-root
        fstype: ext4
        label: dev-root

      - id: mount-root
        type: mount
        device: format-root
        path: /

      - id: mount-efi
        type: mount
        device: format-efi
        path: /boot/efi

      # =====================================
      # HDD
      # User home directories and development
      # =====================================

      - id: disk-hdd
        type: disk
        path: /dev/vdb
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: false

      # Home partition - entire HDD

      - id: partition-home
        type: partition
        device: disk-hdd
        number: 1
        size: -1
        preserve: false

      - id: format-home
        type: format
        volume: partition-home
        fstype: ext4
        label: dev-home

      - id: mount-home
        type: mount
        device: format-home
        path: /home

  # =====================================
  # System Packages
  # =====================================

  packages:
    - qemu-guest-agent
    - pciutils
    - ubuntu-drivers-common
    - waypipe
    - ncurses-bin
    - mokutil

  # =====================================
  # Installation Completion
  # =====================================

  shutdown: reboot
```

GPU drivers will be installed after provisioning the virtual machine, as the
required drivers depend on the physical GPU.

> [!WARNING] The storage configuration is destructive to the specified virtual
> disks.
>
> Only use this configuration when provisioning a new virtual machine or
> intentionally reinstalling an existing one.

#### Create the Metadata

Create the `meta-data` configuration file.

```bash
sudo nvim /opt/libvirt/images/dev/autoinstall/meta-data
```

Paste the following.

```yaml
instance-id: dev
local-hostname: dev
```

#### Secure the Configuration Files

Restrict access to the configuration files.

```bash
sudo chmod 600 \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

#### Generate the Seed ISO

Generate the cloud-init seed ISO.

```bash
sudo cloud-localds \
  /var/lib/libvirt/images/dev/seed.iso \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

Validate that the seed ISO has been created.

```bash
sudo ls -lh /var/lib/libvirt/images/dev/seed.iso
```

The seed ISO contains the installation credentials and should be treated as
sensitive infrastructure data.

### Configure the GPU Devices

Identify the libvirt node devices associated with the physical GPU.

```bash
virsh nodedev-list --cap pci
```

For example:

```text
pci_0000_01_00_0
pci_0000_01_00_1
```

Define the selected GPU devices.

```bash
GPU_DEVICE="pci_0000_01_00_0"
GPU_AUDIO_DEVICE="pci_0000_01_00_1"
```

Validate the selected devices.

```bash
virsh nodedev-dumpxml "$GPU_DEVICE"
virsh nodedev-dumpxml "$GPU_AUDIO_DEVICE"
```

Replace these node device names with those corresponding to the actual physical
GPU.

### Start the Virtual Machine

Create and start the development machine using `virt-install`.

The physical GPU will be attached using managed PCI passthrough.

The virtual VirtIO graphics device and SPICE display will be retained for
installation, troubleshooting and administration.

```bash
sudo virt-install \
  --connect qemu:///system \
  --name dev \
  --virt-type kvm \
  --memory 16384 \
  --vcpus 6 \
  --cpu host-passthrough \
  --machine q35 \
  --boot uefi \
  --osinfo detect=on,name=ubuntu-lts-latest \
  --disk path=/var/lib/libvirt/images/dev/system.qcow2,size=64,format=qcow2,bus=virtio,discard=unmap,cache=none \
  --disk path=/home/libvirt/images/dev/storage.qcow2,size=500,format=qcow2,bus=virtio,cache=none \
  --disk path=/var/lib/libvirt/images/dev/seed.iso,device=cdrom,readonly=on \
  --location /var/lib/libvirt/images/iso/ubuntu-26.04.1-live-server-amd64.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  --network network=default,model=virtio \
  --graphics spice,listen=none \
  --video virtio \
  --hostdev "$GPU_DEVICE" \
  --hostdev "$GPU_AUDIO_DEVICE" \
  --channel unix,target.type=virtio,target.name=org.qemu.guest_agent.0 \
  --console pty,target.type=serial \
  --extra-args "autoinstall console=tty0 console=ttyS0,115200n8" \
  --noautoconsole
```

If the GPU exposes additional PCI functions that need to be assigned, include
additional `--hostdev` arguments.

If the installed version of `virt-install` does not recognise
`ubuntu-lts-latest`, inspect the available operating system variants.

```bash
virt-install --osinfo list | grep -i ubuntu
```

Alternatively, provision the virtual machine without the `--hostdev` arguments
and attach the GPU after installation using Virtual Machine Manager or the
libvirt domain configuration.

### Monitor the Installation

Connect to the serial console.

```bash
virsh console dev
```

To disconnect from the serial console, press `Ctrl + ]`.

The installation can also be monitored through Virtual Machine Manager.

```bash
virt-manager
```

Inspect the virtual machine state.

```bash
virsh domstate dev
```

### Validate the Virtual Machine Configuration

Inspect the virtual machine configuration.

```bash
virsh dumpxml dev
```

Inspect the configured GPU devices.

```bash
virsh dumpxml dev \
  | sed -n '/<hostdev /,/<\/hostdev>/p'
```

Validate that the PCI host devices use managed binding.

```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
```

### Retrieve the VM IP Address

Once the virtual machine has completed installation, retrieve its IP address.

```bash
virsh domifaddr dev
```

To retrieve only the first IPv4 address:

```bash
virsh domifaddr dev --source lease \
  | awk '$3 == "ipv4" {
      split($4, a, "/")
      print a[1]
      exit
    }'
```

Alternatively, retrieve the IP address through the QEMU guest agent.

```bash
virsh domifaddr dev --source agent
```

Inspect the DHCP leases associated with the default virtual network.

```bash
virsh net-dhcp-leases default
```

## Configure SSH Access

### Configure the SSH Client

The dedicated SSH key was generated during the automated installation
configuration.

Create the SSH configuration directory on the host.

```bash
mkdir -p ~/.ssh/conf.d

chmod 700 ~/.ssh
chmod 700 ~/.ssh/conf.d
```

Create the primary SSH configuration file if it does not exist.

```bash
touch ~/.ssh/config
chmod 600 ~/.ssh/config
```

Edit the SSH configuration.

```bash
nvim ~/.ssh/config
```

Ensure the following directive is present near the beginning of the file.

```sshconfig
Include ~/.ssh/conf.d/*.conf
```

Retain any existing SSH configuration.

Using a separate configuration file for each machine avoids overwriting existing
SSH hosts.

### Configure the Development Machine

Retrieve the IPv4 address of the development machine.

```bash
dev_ip_address=$(
  virsh domifaddr dev --source lease \
    | awk '$3 == "ipv4" {
        split($4, a, "/")
        print a[1]
        exit
      }'
)
```

Validate that an IP address has been retrieved.

```bash
echo "$dev_ip_address"
```

Generate the SSH configuration.

```bash
if [ -n "$dev_ip_address" ]; then
  cat > ~/.ssh/conf.d/dev.conf <<EOF
Host dev
    HostName $dev_ip_address
    User cmamon
    IdentityFile ~/.ssh/id_ed25519_dev
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
EOF

  chmod 600 ~/.ssh/conf.d/dev.conf
else
  echo "Unable to retrieve the development VM IP address." >&2
fi
```

The resulting SSH configuration should look similar to the following.

```sshconfig
Host dev
    HostName 192.168.122.100
    User cmamon
    IdentityFile ~/.ssh/id_ed25519_dev
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### Connect to the Development Machine

Connect to the virtual machine.

```bash
ssh dev
```

Inspect the effective SSH configuration.

```bash
ssh -G dev
```

### Configure a Static DHCP Reservation (Optional)

By default, the development machine receives its IP address through DHCP.

To ensure the SSH configuration remains valid, configure a DHCP reservation
using the virtual machine's MAC address.

Retrieve the MAC address.

```bash
virsh domiflist dev
```

Inspect the virtual network configuration and DHCP leases.

```bash
virsh net-dumpxml default
virsh net-dhcp-leases default
```

Select an unused IP address within the virtual network's subnet, preferably
outside its dynamic DHCP allocation range.

For example:

```bash
DEV_MAC="52:54:00:AA:BB:CC"
DEV_IP="192.168.122.50"
```

Replace both values with those appropriate to the environment.

Create the DHCP reservation.

```bash
virsh net-update default \
  add-last ip-dhcp-host \
  "<host mac='$DEV_MAC' name='dev' ip='$DEV_IP'/>" \
  --live \
  --config
```

Restart the guest or renew its DHCP lease.

Validate the new IP address.

```bash
virsh domifaddr dev
```

Update the `HostName` in:

```text
~/.ssh/conf.d/dev.conf
```

### Remove the Installation Media

Once installation has completed successfully, inspect the attached storage
devices.

```bash
virsh domblklist dev --details
```

Identify the CD-ROM device associated with `seed.iso`.

For example, if the target is `sda`, eject the seed ISO.

```bash
virsh change-media dev sda \
  --eject \
  --live \
  --config
```

Replace `sda` with the actual CD-ROM target.

Once the seed ISO is no longer required, it can be removed.

```bash
sudo rm -i /var/lib/libvirt/images/dev/seed.iso
```

Retain the infrastructure configuration files if the machine may need to be
recreated in the future.

## Configure the Guest Operating System

The following commands should be executed inside the development machine unless
otherwise specified.

Connect to the machine.

```bash
ssh dev
```

### Update System Packages

Update the guest operating system.

```bash
sudo apt update
sudo apt upgrade -y
```

### Validate the QEMU Guest Agent

Inspect the guest agent service.

```bash
systemctl status qemu-guest-agent
```

Start the guest agent if it is not running.

```bash
sudo systemctl start qemu-guest-agent
```

From the host, validate guest agent communication.

```bash
virsh qemu-agent-command dev '{"execute":"guest-ping"}'
```

### Validate the Storage Configuration

Inspect the available block devices.

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
```

Inspect the mounted filesystems.

```bash
df -hT
```

Validate the filesystem mount points.

```bash
findmnt /
findmnt /boot/efi
findmnt /home
```

The expected storage configuration is as follows.

| Device | Mount Point | Filesystem | | --- | --- | --- | | `/dev/vda1` |
`/boot/efi` | FAT32 | | `/dev/vda2` | `/` | ext4 | | `/dev/vdb1` | `/home` |
ext4 |

## Configure the Guest GPU

### Validate PCIe Passthrough

Inside the development machine, inspect the available graphics devices.

```bash
lspci -Dnnk | grep -EA3 \
  'VGA compatible controller|3D controller|Display controller|Audio device'
```

The guest should report both the virtual VirtIO graphics device and the physical
GPU.

The physical GPU's PCI address inside the guest may differ from its PCI address
on the host.

### NVIDIA GPU Configuration

Complete this section if the physical GPU is an NVIDIA GPU.

#### Identify Available Drivers

List the available compute-oriented NVIDIA drivers.

```bash
ubuntu-drivers list --gpgpu
```

#### Install NVIDIA Drivers

Install the recommended NVIDIA driver for compute workloads.

```bash
sudo ubuntu-drivers install --gpgpu
```

Reboot the development machine.

```bash
sudo reboot
```

Reconnect from the host.

```bash
ssh dev
```

#### Validate NVIDIA GPU Access

Inspect the GPU and driver information.

```bash
nvidia-smi
```

Retrieve detailed GPU information.

```bash
nvidia-smi \
  --query-gpu=name,driver_version,memory.total,temperature.gpu \
  --format=csv
```

Inspect the available NVIDIA device files.

```bash
ls -l /dev/nvidia*
```

#### Monitor GPU Utilisation

Monitor GPU utilisation in real time.

```bash
watch -n 1 nvidia-smi
```

#### Install the CUDA Toolkit (Optional)

The NVIDIA driver provides the foundation for CUDA workloads.

A separate CUDA Toolkit installation is only required when developing
applications that depend on CUDA development tools, such as the `nvcc` compiler.

Many machine learning frameworks distribute their own CUDA runtime libraries.

Install a CUDA Toolkit version compatible with the selected NVIDIA driver, GPU
and guest operating system.

Refer to NVIDIA's official CUDA installation guide.

### AMD GPU Configuration

Complete this section if the physical GPU is an AMD GPU.

#### Validate the AMD GPU Driver

Ubuntu normally provides the `amdgpu` kernel driver.

Inspect the active GPU driver.

```bash
lspci -nnk | grep -EA3 \
  'VGA compatible controller|3D controller|Display controller'
```

Inspect the GPU rendering and compute devices.

```bash
ls -l /dev/dri/
ls -l /dev/kfd
```

The `/dev/kfd` device is relevant to supported AMD compute GPUs.

#### Configure GPU Permissions

Add the development user to the appropriate GPU access groups.

```bash
sudo usermod -aG render,video "$USER"
```

Log out and back in for the changes to take effect.

Validate the group membership.

```bash
groups
```

#### Install ROCm (Optional)

For AMD GPU compute workloads, install a ROCm version compatible with the
physical GPU and guest operating system.

Refer to AMD's official ROCm compatibility matrix and installation documentation
before installing.

Once ROCm has been installed, validate the configuration.

```bash
rocminfo
```

### Validate GPU Compute (Optional)

If a GPU-enabled version of PyTorch has been installed, validate that the
framework can access the physical GPU.

```bash
python3 - <<'PY'
import torch

print("PyTorch version:", torch.__version__)
print("CUDA version:", torch.version.cuda)
print("ROCm version:", torch.version.hip)
print("GPU available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU count:", torch.cuda.device_count())
    print("GPU:", torch.cuda.get_device_name(0))

    x = torch.rand((1024, 1024), device="cuda")
    y = x @ x

    print("Result device:", y.device)
else:
    print("No supported GPU available.")
PY
```

PyTorch uses the `torch.cuda` interface for both CUDA and ROCm builds.

A successful result should report that the GPU is available and that the
resulting tensor resides on the GPU device.

## Configure the Development Environment

### Configure Ghostty Terminal Support

If we are using the Ghostty terminal, the development machine may require the
corresponding terminfo configuration.

From the host, install the Ghostty terminfo definition on the development
machine.

```bash
infocmp -x xterm-ghostty \
  | ssh dev 'tic -x -'
```

Validate the installed terminfo configuration.

```bash
ssh dev 'infocmp xterm-ghostty'
```

#### Enable Colour Support

Inside the development machine, edit the Bash configuration.

```bash
nvim ~/.bashrc
```

Locate the terminal colour detection configuration.

Update it to include Ghostty.

```bash
# Enable colour for supported terminal emulators.
case "$TERM" in
    xterm-color|*-256color|*ghostty)
        color_prompt=yes
        ;;
esac
```

Reload the Bash configuration.

```bash
source ~/.bashrc
```

Validate the terminal configuration.

```bash
echo "$TERM"
tput colors
```

## Configure Waypipe

Waypipe allows graphical Wayland applications running inside the development
machine to be displayed on the host's Wayland desktop through an SSH connection.

This allows applications to execute inside the virtual machine while integrating
with the host's desktop environment.

A complete graphical desktop environment is not required inside the development
machine for native Wayland application forwarding.

### Waypipe Architecture

```mermaid
flowchart LR
    subgraph Host["Pop!_OS Host"]
        Desktop["Wayland Compositor"]
        HostGPU["Host GPU"]
        Client["Waypipe Client"]
        SSHClient["SSH Client"]

        HostGPU --> Desktop
        Client --> Desktop
        SSHClient --> Client
    end

    subgraph Guest["Development VM"]
        PhysicalGPU["Passed-through GPU"]
        Application["Wayland Application"]
        Server["Waypipe Server"]
        SSHServer["SSH Server"]

        PhysicalGPU -->|Rendering or Compute| Application
        Application --> Server
        Server --> SSHServer
    end

    SSHServer <-->|Encrypted SSH Connection| SSHClient
```

The application executes inside the guest.

Where supported by the application, GPU driver and Waypipe, rendering can be
performed by the passed-through GPU.

Waypipe forwards the application display to the host's Wayland compositor.

GPU passthrough and Waypipe are independent technologies. Waypipe does not
itself provide GPU passthrough.

### Validate the Host Wayland Session

On the host, validate that the current desktop session uses Wayland.

```bash
echo "$XDG_SESSION_TYPE"
echo "$WAYLAND_DISPLAY"
```

The session type should report:

```text
wayland
```

### Install Waypipe on the Host

On the Pop!\_OS host, install Waypipe.

```bash
sudo apt update
sudo apt install -y waypipe
```

### Install Waypipe on the Guest

Waypipe is included in the automated installation configuration.

If it has not been installed, install it manually.

```bash
ssh dev 'sudo apt update && sudo apt install -y waypipe'
```

### Validate Waypipe Versions

Inspect the version installed on the host.

```bash
waypipe --version
```

Inspect the version installed on the guest.

```bash
ssh dev 'waypipe --version'
```

Ensure the installed versions are compatible.

Using matching versions is recommended where possible.

### Test Wayland Application Forwarding

Install a native Wayland test application inside the guest.

```bash
ssh dev 'sudo apt install -y weston'
```

From the host, launch the application using Waypipe.

```bash
waypipe ssh dev weston-terminal
```

The application should appear on the host's Wayland desktop, while executing
inside the development machine.

### Launch Graphical Applications

Applications installed inside the development machine can be launched using the
following command structure.

```bash
waypipe ssh dev <application>
```

#### GTK Applications

GTK applications can be explicitly configured to use the Wayland backend.

```bash
waypipe ssh dev env \
  GDK_BACKEND=wayland \
  <application>
```

#### Qt Applications

Qt applications can be explicitly configured to use the Wayland platform plugin.

```bash
waypipe ssh dev env \
  QT_QPA_PLATFORM=wayland \
  <application>
```

The corresponding Qt Wayland platform plugin must be installed inside the guest.

#### Chromium and Electron Applications

Chromium and compatible Electron applications may support native Wayland
execution using Ozone.

```bash
waypipe ssh dev <application> \
  --ozone-platform=wayland
```

The exact arguments depend on the application and its version.

### Configure Waypipe Compression

Waypipe supports compression of forwarded graphical data.

For a local virtual machine, compression may introduce unnecessary CPU overhead.
For remote machines, compression can reduce network bandwidth usage.

An example using LZ4 compression:

```bash
waypipe --compress lz4 ssh dev <application>
```

An example using Zstandard compression:

```bash
waypipe --compress zstd ssh dev <application>
```

Inspect the supported options on the installed version.

```bash
waypipe --help
```

### Configure GPU Rendering

Inspect the available rendering devices inside the development machine.

```bash
ssh dev 'ls -l /dev/dri/'
```

Inspect the available PCI-associated rendering devices.

```bash
ssh dev 'ls -l /dev/dri/by-path/'
```

If multiple rendering devices are available, the application may select the
virtual GPU instead of the physical GPU.

GPU selection depends on the application, graphics API and installed driver.

For applications using Mesa, it may be possible to select a specific physical
GPU using `DRI_PRIME`.

For example:

```bash
waypipe ssh dev env \
  DRI_PRIME=1 \
  <application>
```

This is not a universal GPU selection mechanism and should not be assumed to
work for every NVIDIA or Vulkan application.

Recent versions of Waypipe also support selecting local and remote DRM devices
through `--drm-node` and `--remote-node`, where available.

Inspect the installed version before using these options.

```bash
waypipe --help
```

### Configure a Waypipe Shell Function (Optional)

To simplify launching graphical applications from the host, add the following
function to `~/.bashrc`.

```bash
dev-gui() {
    waypipe ssh dev "$@"
}
```

Reload the shell configuration.

```bash
source ~/.bashrc
```

Graphical applications can now be launched using:

```bash
dev-gui weston-terminal
```

Or:

```bash
dev-gui env GDK_BACKEND=wayland <application>
```

### Troubleshoot Waypipe Rendering

If graphical applications fail due to DMA-BUF or GPU interoperability issues,
test application forwarding without DMA-BUF support.

```bash
waypipe --no-gpu ssh dev weston-terminal
```

This disables Waypipe's GPU buffer handling. It does not remove the physical GPU
from the virtual machine.

CPU-based graphical forwarding and GPU compute workloads may still be available
independently.

Waypipe is intended for forwarding individual Wayland applications.

For graphics-intensive applications, high-refresh-rate displays, gaming or
complete remote desktop sessions, alternative display streaming solutions may be
more appropriate.

## Manage the Development Machine

The following commands should be executed on the host.

### List Virtual Machines

```bash
virsh list --all
```

### Start the Machine

```bash
virsh start dev
```

### Shut Down the Machine

```bash
virsh shutdown dev
```

### Restart the Machine

```bash
virsh reboot dev
```

### Forcefully Stop the Machine

If the virtual machine becomes unresponsive and cannot be shut down normally, it
can be forcefully stopped.

```bash
virsh destroy dev
```

> [!WARNING] `virsh destroy` is equivalent to disconnecting power from a
> physical machine.
>
> Unsaved data may be lost.
>
> It does not delete the virtual machine or its storage.

### Connect to the Serial Console

```bash
virsh console dev
```

Disconnect using `Ctrl + ]`.

### Configure Automatic Startup

Configure the virtual machine to start automatically when the host boots.

```bash
virsh autostart dev
```

Disable automatic startup.

```bash
virsh autostart dev --disable
```

GPU passthrough must be functioning reliably before automatic startup is
enabled.

### Inspect Resource Utilisation

Inspect the virtual machine configuration and resource allocation.

```bash
virsh dominfo dev
```

Inspect detailed resource statistics.

```bash
virsh domstats dev
```

Monitor running virtual machines.

```bash
watch -n 2 virsh list
```

### Inspect Virtual Storage

List the attached virtual storage devices.

```bash
virsh domblklist dev --details
```

Inspect virtual block device statistics.

```bash
virsh domblkstat dev vda
virsh domblkstat dev vdb
```

Inspect physical disk image sizes.

```bash
sudo du -h \
  /var/lib/libvirt/images/dev/system.qcow2 \
  /home/libvirt/images/dev/storage.qcow2
```

### Edit the Machine Configuration

Edit the libvirt domain configuration.

```bash
virsh edit dev
```

Most persistent hardware configuration changes require the virtual machine to be
shut down and started again.

### Back Up the Machine Configuration

Create a backup of the persistent virtual machine configuration.

```bash
virsh dumpxml --inactive dev \
  | sudo tee /opt/libvirt/images/dev/domain.xml > /dev/null
```

Restrict access to the configuration backup.

```bash
sudo chmod 600 /opt/libvirt/images/dev/domain.xml
```

This backs up the virtual machine definition only.

A complete backup should also include:

- SSD-backed virtual disk image.
- HDD-backed virtual disk image.
- UEFI NVRAM.
- Autoinstall configuration.
- Any external storage dependencies.

Virtual disk images should be backed up while the virtual machine is stopped or
through an appropriate live backup mechanism.

### Restore the Machine Configuration

If the virtual machine definition has been removed but its storage remains
intact, it may be recreated using the saved domain configuration.

```bash
sudo virsh define /opt/libvirt/images/dev/domain.xml
```

Ensure all referenced disk images, PCI devices and firmware files remain
available.

## Delete the Development Machine

The following commands should be executed on the Pop!\_OS host.

> [!CAUTION] Deleting the virtual machine's writable disk images permanently
> deletes the operating system, installed applications, user configuration and
> all data stored in the guest's `/home`.
>
> Back up any required data before proceeding.

### Inspect the Machine Storage

Inspect the attached virtual storage devices.

```bash
virsh domblklist dev --details
```

Inspect the persistent configuration.

```bash
virsh dumpxml --inactive dev
```

Confirm that the disk images belong exclusively to the development machine.

### Shut Down the Machine

Shut down the virtual machine.

```bash
virsh shutdown dev
```

Confirm that the virtual machine is stopped.

```bash
virsh domstate dev
```

The expected state is:

```text
shut off
```

Do not continue until the machine has stopped.

### Remove the Virtual Machine Definition

Remove the virtual machine definition and its associated UEFI NVRAM.

```bash
virsh undefine dev \
  --nvram \
  --snapshots-metadata
```

This deliberately retains the virtual disk images, allowing them to be inspected
before deletion.

If libvirt reports that a managed save or checkpoint metadata exists, inspect
and remove those resources as appropriate before retrying.

### Remove the Virtual Disk Images

Inspect the remaining files.

```bash
sudo ls -lah /var/lib/libvirt/images/dev/
sudo ls -lah /home/libvirt/images/dev/
```

Explicitly delete the development machine's system disk.

```bash
sudo rm -i \
  /var/lib/libvirt/images/dev/system.qcow2
```

Explicitly delete the development machine's development disk.

```bash
sudo rm -i \
  /home/libvirt/images/dev/storage.qcow2
```

If the seed ISO still exists, remove it.

```bash
sudo rm -i \
  /var/lib/libvirt/images/dev/seed.iso
```

Explicit deletion avoids relying on `--remove-all-storage`, which can have
unintended consequences if additional storage devices have been attached to the
virtual machine.

### Remove the Storage Directories

If the storage directories are empty, remove them.

```bash
sudo rmdir /var/lib/libvirt/images/dev
sudo rmdir /home/libvirt/images/dev
```

Using `rmdir` rather than `rm -rf` is intentional.

It will refuse to delete directories containing unexpected files.

The shared Ubuntu installation ISO directory will be retained for future virtual
machine installations.

### Remove the SSH Configuration

Remove the development machine's SSH client configuration.

```bash
rm -i ~/.ssh/conf.d/dev.conf
```

Remove the corresponding SSH known-host entries if the machine will be
recreated.

```bash
ssh-keygen -R dev
```

Also remove the entry associated with the machine's previous IP address, where
applicable.

```bash
ssh-keygen -R <previous-vm-ip-address>
```

Only remove known-host entries when the corresponding machine has intentionally
been deleted or replaced.

The dedicated SSH key can be retained for future provisioning.

### Remove the DHCP Reservation (Optional)

If a static DHCP reservation was configured, inspect the default network
configuration.

```bash
virsh net-dumpxml default
```

Remove the reservation using its original MAC and IP addresses.

```bash
virsh net-update default \
  delete ip-dhcp-host \
  "<host mac='$DEV_MAC' name='dev' ip='$DEV_IP'/>" \
  --live \
  --config
```

Ensure `DEV_MAC` and `DEV_IP` contain the original reservation values before
executing the command.

### Remove the Infrastructure Configuration (Optional)

The infrastructure configuration is retained by default so that the development
machine can be recreated.

Inspect the configuration directory.

```bash
sudo ls -lah /opt/libvirt/images/dev/
sudo ls -lah /opt/libvirt/images/dev/autoinstall/
```

If the configuration is no longer required, explicitly remove the Autoinstall
files.

```bash
sudo rm -i \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

Remove the Autoinstall directory.

```bash
sudo rmdir /opt/libvirt/images/dev/autoinstall
```

Remove any domain configuration backups only if they are no longer required.

Finally, remove the infrastructure directory if it is empty.

```bash
sudo rmdir /opt/libvirt/images/dev
```

### Validate Machine Removal

Confirm that the development machine is no longer registered.

```bash
virsh list --all
```

Validate the host storage.

```bash
df -h
```

If dynamic GPU binding was used, inspect whether the GPU has been reattached to
its original host driver.

```bash
lspci -nnk -s 01:00.0
```

If permanent VFIO binding was configured, the GPU will remain bound to VFIO
until the host configuration is reverted.

## Troubleshooting

### KVM Hardware Acceleration Is Unavailable

Validate hardware virtualisation support.

```bash
kvm-ok
```

Inspect the loaded KVM modules.

```bash
lsmod | grep kvm
```

Validate that hardware virtualisation is enabled in the host's BIOS or UEFI
firmware.

### Libvirt Permission Errors

Inspect the current user's group membership.

```bash
groups
```

Validate the libvirt connection.

```bash
virsh uri
```

Confirm that the connection uses:

```text
qemu:///system
```

If group membership has recently changed, log out and back in.

### GPU IOMMU Group Is Not Viable

Inspect the GPU's IOMMU group.

```bash
ls -l \
  /sys/bus/pci/devices/0000:01:00.0/iommu_group/devices/
```

Ensure all relevant endpoint devices within the group are appropriately isolated
from their host drivers.

Do not detach devices required for host operation.

### GPU Is Already in Use

Inspect the active host GPU driver.

```bash
lspci -nnk -s 01:00.0
```

For NVIDIA GPUs, inspect active GPU processes.

```bash
nvidia-smi
```

The host must release the GPU before it can be assigned to the virtual machine.

If the host's desktop compositor uses the selected GPU, configure another GPU
for the host before attempting passthrough.

### GPU Is Not Visible Inside the Guest

Inspect the configured PCI host devices.

```bash
virsh dumpxml dev \
  | sed -n '/<hostdev /,/<\/hostdev>/p'
```

Inside the guest, inspect the available PCI devices.

```bash
lspci -Dnnk
```

Confirm that the correct physical devices were selected when creating the
virtual machine.

### NVIDIA Driver Fails to Load

Inside the guest, inspect the kernel messages.

```bash
sudo dmesg | grep -Ei 'nvidia|nouveau|NVRM'
```

Check whether Secure Boot is enabled.

```bash
mokutil --sb-state
```

If Secure Boot is enabled, ensure that the NVIDIA kernel modules are
appropriately signed and that any required Machine Owner Key enrolment has been
completed.

### Virtual Machine Fails to Start

Inspect the QEMU logs.

```bash
sudo tail -n 100 /var/log/libvirt/qemu/dev.log
```

Inspect the libvirt service logs.

```bash
sudo journalctl \
  -u libvirtd \
  -u virtqemud \
  -b \
  --no-pager
```

Depending on the installed libvirt version, either the monolithic `libvirtd`
service or modular `virtqemud` service may be used.

### Storage Permission Errors

If QEMU cannot access the HDD-backed virtual disk, inspect the directory
permissions.

```bash
namei -l /home/libvirt/images/dev/storage.qcow2
```

Inspect the storage directory.

```bash
sudo ls -lah /home/libvirt/images/dev/
```

Inspect security-related kernel messages.

```bash
sudo journalctl -k -b \
  | grep -Ei 'apparmor|denied'
```

Ensure that the QEMU service account can traverse the parent directories and
access the disk images.

Avoid recursively changing permissions on `/home` or disabling AppArmor to
resolve storage permission issues.

### Virtual Machine Has No IP Address

Inspect the default virtual network.

```bash
virsh net-list --all
```

Inspect the virtual machine interfaces.

```bash
virsh domiflist dev
```

Inspect the DHCP leases.

```bash
virsh net-dhcp-leases default
```

Attempt to retrieve the guest IP address through the guest agent.

```bash
virsh domifaddr dev --source agent
```

If necessary, connect through the serial console and inspect the guest network
configuration.

```bash
virsh console dev
```

Inside the guest:

```bash
ip -br address
ip route
```

### SSH Connection Fails

Inspect the effective SSH client configuration.

```bash
ssh -G dev
```

Enable verbose SSH logging.

```bash
ssh -vvv dev
```

Validate that the correct identity file and IP address are configured.

Inside the guest, inspect the SSH service.

```bash
sudo systemctl status ssh
```

### Waypipe Application Fails to Launch

Validate the host's Wayland session.

```bash
echo "$XDG_SESSION_TYPE"
echo "$WAYLAND_DISPLAY"
```

Validate that Waypipe is installed on both machines.

```bash
waypipe --version
ssh dev 'waypipe --version'
```

Validate SSH connectivity.

```bash
ssh dev
```

Attempt to launch a known native Wayland application.

```bash
waypipe ssh dev weston-terminal
```

If the application fails due to GPU buffer handling, test with:

```bash
waypipe --no-gpu ssh dev weston-terminal
```

Applications that only support X11 cannot be forwarded directly as native
Wayland applications through Waypipe.

### Revert Permanent GPU Binding

If the physical GPU was permanently reserved for VFIO and needs to be returned
to the host, inspect the VFIO configuration.

```bash
sudo nvim /etc/modprobe.d/vfio.conf
```

Remove the corresponding GPU vendor and device IDs.

Regenerate the initial RAM filesystem.

```bash
sudo update-initramfs -u -k all
```

If VFIO kernel parameters were explicitly configured through kernelstub, remove
those corresponding parameters as well.

Reboot the host.

```bash
sudo reboot
```

Validate that the GPU has returned to its native host driver.

```bash
lspci -nnk -s 01:00.0
```

## References

- [Linux KVM](https://www.linux-kvm.org/)
- [Libvirt](https://libvirt.org/)
- [Libvirt Domain XML Configuration](https://libvirt.org/formatdomain.html)
- [Libvirt Network XML Configuration](https://libvirt.org/formatnetwork.html)
- [Libvirt Node Device Management](https://libvirt.org/drvnodedev.html)
- [Virt-install Manual](https://manpages.debian.org/unstable/virtinst/virt-install.1.en.html)
- [System76 Kernelstub Documentation](https://support.system76.com/support/kernelstub/)
- [System76 Graphics Switching](https://support.system76.com/support/graphics-switch-pop/)
- [Ubuntu Server Downloads](https://releases.ubuntu.com/resolute/)
- [Ubuntu Autoinstall Reference](https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html)
- [Ubuntu GPU Virtualisation](https://ubuntu.com/server/docs/how-to/graphics/gpu-virtualization-with-qemu-kvm/)
- [Cloud-init Documentation](https://cloudinit.readthedocs.io/)
- [NVIDIA CUDA Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)
- [AMD ROCm Documentation](https://rocm.docs.amd.com/)
- [Waypipe Manual](https://manpages.debian.org/unstable/waypipe/waypipe.1.en.html)
- [Ghostty Documentation](https://ghostty.org/docs)
- [Mermaid Documentation](https://mermaid.js.org/)
