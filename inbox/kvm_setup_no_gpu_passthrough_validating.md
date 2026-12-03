KVM Setup No GPU Passthrough (Validating)

<!-- TOC -->

## Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Overview](#1-overview)
- [2. Host Configuration](#2-host-configuration)
- [3. Storage Configuration](#3-storage-configuration)
- [4. Ubuntu Server Installation Media](#4-ubuntu-server-installation-media)
- [5. Automated VM Provisioning](#5-automated-vm-provisioning)
- [6. Create the Development Virtual Machine](#6-create-the-development-virtual-machine)
- [7. Network and SSH Configuration](#7-network-and-ssh-configuration)
- [8. Ghostty Terminal Configuration](#8-ghostty-terminal-configuration)
- [9. Waypipe Configuration](#9-waypipe-configuration)
- [10. Post-installation Validation](#10-post-installation-validation)
- [11. Virtual Machine Management](#11-virtual-machine-management)
- [12. Remove the Development Virtual Machine](#12-remove-the-development-virtual-machine)
- [13. Command Reference](#13-command-reference)
- [14. References](#14-references)

<!-- /TOC -->

## 1. Overview

This guide covers the installation and configuration of an Ubuntu Server
development virtual machine on a Pop!\_OS host using QEMU/KVM and libvirt.

The virtual machine utilises both the SSD and HDD of the host, with the
operating system installed on the SSD and user data stored on the HDD.

The installation is automated using Ubuntu Autoinstall and cloud-init.

### 1.1. Machine Specifications

| Component              | Configuration             |
| ---------------------- | ------------------------- |
| Host OS                | Pop!\_OS                  |
| Guest OS               | Ubuntu Server 26.04.1 LTS |
| Hypervisor             | QEMU/KVM                  |
| Management             | libvirt                   |
| Architecture           | x86_64                    |
| Machine type           | Q35                       |
| Firmware               | UEFI                      |
| CPU                    | 6 vCPUs                   |
| CPU mode               | Host passthrough          |
| Memory                 | 16 GiB                    |
| System disk            | 64 GiB (SSD)              |
| Storage disk           | 500 GiB (HDD)             |
| Disk format            | QCOW2                     |
| Disk interface         | VirtIO                    |
| Networking             | VirtIO / NAT              |
| Graphics               | VirtIO / SPICE            |
| GPU passthrough        | None                      |
| Remote access          | SSH                       |
| Application forwarding | Waypipe                   |
| Timezone               | Australia/Melbourne       |
| Hostname               | dev                       |
| Username               | cmamon                    |

### 1.2. System Architecture

```mermaid
flowchart TB
    subgraph HOST["Pop!_OS Host"]
        CPU["Physical CPU"]
        RAM["Physical Memory"]
        SSD["Physical SSD"]
        HDD["Physical HDD"]
        WAYLAND["Wayland Compositor"]

        subgraph VIRT["Virtualisation Layer"]
            LIBVIRT["libvirt"]
            KVM["QEMU / KVM"]
            LIBVIRT --> KVM
        end

        subgraph VM["Ubuntu Server - dev"]
            VCPU["6 vCPUs"]
            VRAM["16 GiB RAM"]
            ROOT["System Disk - 64 GiB"]
            HOME["Storage Disk - 500 GiB"]
            GPU["VirtIO Graphics"]
            APPS["Development Applications"]
            SSH["SSH Server"]
        end

        CPU --> KVM
        RAM --> KVM
        KVM --> VCPU
        KVM --> VRAM
        KVM --> GPU

        SSD --> ROOT
        HDD --> HOME

        APPS --> SSH
        SSH <-->|Waypipe| WAYLAND
    end
```

No physical GPU is assigned to the virtual machine. Graphical applications can
be forwarded to the host's Wayland compositor using Waypipe.

______________________________________________________________________

## 2. Host Configuration

### 2.1. Install KVM Packages

Run the following commands on the Pop!\_OS host.

Update the package index:

```bash
sudo apt update
```

Install the required virtualisation packages:

> [!note]
> Package qemu-kvm is a virtual package provided by:
>  qemu-system-x86-hwe 1:10.2.1+ds-1ubuntu4.4 (= 1:10.2.1+ds-1ubuntu4.4)
>  qemu-system-x86 1:10.2.1+ds-1ubuntu3.4 (= 1:10.2.1+ds-1ubuntu3.4)
>  qemu-system-x86 is Ubuntu’s standard QEMU package for your release.                                                                                                                                                                                                  
>
> qemu-system-x86-hwe is the Virtualization Hardware Enablement variant. 
> It’s a separate package track that brings virtualization updates from 
> newer Ubuntu releases back to an LTS. Choose it if you need a specific fix 
> or feature it provides, or if you’re already 
> using Ubuntu’s HWE virtualization stack.                                                                                                                                                                                                                             

```bash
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
  curl
```

Package responsibilities:

| Package               | Purpose                             |
| --------------------- | ----------------------------------- |
| qemu-kvm              | Hardware-accelerated virtualisation |
| libvirt-daemon-system | Virtual machine management services |
| libvirt-clients       | Command-line management tools       |
| virt-manager          | Graphical virtual machine manager   |
| virtinst              | Virtual machine provisioning tools  |
| ovmf                  | UEFI firmware                       |
| swtpm                 | Software TPM support, if required   |
| cpu-checker           | Hardware virtualisation validation  |
| cloud-image-utils     | Cloud-init seed image generation    |
| openssl               | Password hash generation            |
| curl                  | Installation media downloads        |

### 2.2. Verify Hardware Virtualisation

Verify that KVM acceleration is available:

```bash
kvm-ok
```

Expected output:

```text
INFO: /dev/kvm exists
KVM acceleration can be used
```

If KVM acceleration is unavailable, verify that Intel VT-x or AMD-V is enabled
in the host's BIOS or UEFI settings.

### 2.3. Configure User Permissions

Add the current user to the required groups:

```bash
sudo usermod -aG libvirt,kvm "$USER"
```

Log out and log back in to apply the group membership changes.

Verify the current user's groups:

```bash
groups
```

### 2.4. Verify libvirt

Check that the system libvirt connection is accessible:

```bash
virsh --connect qemu:///system list --all
```

Configure the system connection as the default for `virsh`:

```bash
export LIBVIRT_DEFAULT_URI=qemu:///system
```

To persist this configuration, add it to `~/.bashrc`:

```bash
echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
```

All VM management commands in this guide explicitly use the system libvirt
connection.

### 2.5. Configure the Default Network

Inspect the available libvirt networks:

```bash
virsh --connect qemu:///system net-list --all
```

If the `default` network exists but is inactive, start it:

```bash
virsh --connect qemu:///system net-start default
```

Configure the network to start automatically:

```bash
virsh --connect qemu:///system net-autostart default
```

The default libvirt network provides NAT networking, DHCP and DNS resolution for
the virtual machine.

```mermaid
flowchart LR
    INTERNET["Internet / LAN"]

    subgraph HOST["Pop!_OS Host"]
        NIC["Physical Network Interface"]
        NAT["libvirt NAT"]
        BRIDGE["virbr0"]
        CLIENT["Host SSH Client"]
    end

    subgraph VM["Development VM"]
        VNIC["VirtIO Network Interface"]
        SSH["SSH Server"]
        APPS["Development Applications"]
    end

    INTERNET <--> NIC
    NIC <--> NAT
    NAT <--> BRIDGE
    BRIDGE <--> VNIC
    CLIENT <-->|SSH| BRIDGE
    VNIC --> SSH
    SSH --> APPS
```

______________________________________________________________________

## 3. Storage Configuration

### 3.1. Storage Architecture

The host contains two physical storage devices:

- An SSD containing the host operating system.
- An HDD mounted directly at `/home`.

The VM uses two separate virtual disk images to take advantage of both physical
storage devices.

```mermaid
flowchart TB
    subgraph HOST["Host Storage"]
        SSD["Physical SSD"]
        HDD["Physical HDD"]

        SSD_DIR["/var/lib/libvirt/images/dev"]
        HDD_DIR["/home/libvirt/images/dev"]

        SSD --> SSD_DIR
        HDD --> HDD_DIR

        SYSTEM["system.qcow2 - 64 GiB"]
        STORAGE["storage.qcow2 - 500 GiB"]

        SSD_DIR --> SYSTEM
        HDD_DIR --> STORAGE
    end

    subgraph GUEST["Guest Storage"]
        VDA["/dev/vda"]
        VDB["/dev/vdb"]

        EFI["/dev/vda1 - FAT32 - 1 GiB"]
        ROOT["/dev/vda2 - ext4"]
        HOME["/dev/vdb1 - ext4"]

        VDA --> EFI
        VDA --> ROOT
        VDB --> HOME

        EFI --> EFI_MOUNT["/boot/efi"]
        ROOT --> ROOT_MOUNT["/"]
        HOME --> HOME_MOUNT["/home"]
    end

    SYSTEM --> VDA
    STORAGE --> VDB
```

### 3.2. Virtual Disk Layout

| Host device | Virtual disk  | Guest device | Capacity |
| ----------- | ------------- | ------------ | -------- |
| SSD         | system.qcow2  | /dev/vda     | 64 GiB   |
| HDD         | storage.qcow2 | /dev/vdb     | 500 GiB  |

### 3.3. Guest Partition Layout

| Device    | Filesystem | Mount point | Size                |
| --------- | ---------- | ----------- | ------------------- |
| /dev/vda1 | FAT32      | /boot/efi   | 1 GiB               |
| /dev/vda2 | ext4       | /           | Remaining SSD space |
| /dev/vdb1 | ext4       | /home       | Entire virtual HDD  |

The virtual machine uses GPT partition tables and UEFI boot.

Swap is disabled during installation.

QCOW2 images are normally allocated on demand. Their configured capacity does
not necessarily represent their initial physical storage consumption.

Ensure that the host has sufficient free space for both images to grow.

### 3.4. Directory Structure

The infrastructure uses the following host directory layout:

```text
/var/lib/libvirt/images/
├── iso/
│   └── ubuntu-26.04.1-live-server-amd64.iso
└── dev/
    ├── system.qcow2
    └── seed.iso

/home/libvirt/images/
└── dev/
    └── storage.qcow2

/opt/libvirt/images/
└── dev/
    └── autoinstall/
        ├── user-data
        └── meta-data

~/.ssh/
├── config
├── conf.d/
│   └── dev.conf
├── id_ed25519
└── id_ed25519.pub
```

The SSH directory belongs to the host user's home directory.

### 3.5. Create Storage Directories

Create the SSD-backed directories:

```bash
sudo mkdir -p /var/lib/libvirt/images/{iso,dev}
```

Create the HDD-backed directory:

```bash
sudo mkdir -p /home/libvirt/images/dev
```

Ensure the libvirt QEMU process has sufficient permissions to access the storage
directories.

On Ubuntu and Pop!\_OS systems using the standard `libvirt-qemu` account:

```bash
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/dev
sudo chown libvirt-qemu:kvm /home/libvirt/images/dev

sudo chmod 750 /var/lib/libvirt/images/dev
sudo chmod 750 /home/libvirt/images/dev
```

Depending on the host configuration, AppArmor or other security policies may
also need to permit access to the HDD-backed storage directory.

### 3.6. Validate Storage Locations

Verify that each directory resides on the intended physical device:

```bash
findmnt -T /var/lib/libvirt/images/iso
findmnt -T /var/lib/libvirt/images/dev
findmnt -T /home/libvirt/images/dev
```

Inspect the physical storage devices:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,ROTA,MOUNTPOINTS
```

Check available storage capacity:

```bash
df -h \
  /var/lib/libvirt/images/dev \
  /home/libvirt/images/dev
```

Do not continue until the storage directories have been verified.

______________________________________________________________________

## 4. Ubuntu Server Installation Media

### 4.1. Download the Ubuntu Server ISO

This configuration uses Ubuntu Server 26.04.1 LTS (Resolute Raccoon).

Download the installation media:

```bash
sudo curl --fail --location \
  --output-dir /var/lib/libvirt/images/iso \
  --remote-name \
  https://releases.ubuntu.com/resolute/ubuntu-26.04.1-live-server-amd64.iso
```

Verify that the installation media exists:

```bash
ls -lh /var/lib/libvirt/images/iso/
```

### 4.2. Verify the ISO Checksum

Download the published checksums:

```bash
cd /var/lib/libvirt/images/iso

sudo curl --fail --location \
  --remote-name \
  https://releases.ubuntu.com/resolute/SHA256SUMS
```

Verify the downloaded server ISO:

```bash
grep 'ubuntu-26.04.1-live-server-amd64.iso$' SHA256SUMS \
  | sha256sum --check
```

For cryptographic verification of the publisher, also verify the signature of
the checksum file using Ubuntu's trusted signing key.

Official Ubuntu releases:

https://releases.ubuntu.com/

______________________________________________________________________

## 5. Automated VM Provisioning

### 5.1. Provisioning Architecture

Ubuntu Autoinstall is used to automate the operating system installation.

Cloud-init provides the installation configuration through a NoCloud seed ISO
generated using `cloud-localds`.

```mermaid
flowchart TD
    USER["user-data"]
    META["meta-data"]
    KEY["SSH Public Key"]
    HASH["Password Hash"]
    ISO["Ubuntu Server ISO"]

    KEY --> USER
    HASH --> USER

    USER --> CLOUD["cloud-localds"]
    META --> CLOUD

    CLOUD --> SEED["seed.iso"]

    ISO --> INSTALL["virt-install"]
    SEED --> INSTALL

    INSTALL --> AUTOINSTALL["Ubuntu Autoinstall"]

    AUTOINSTALL --> PARTITION["Partition Virtual Disks"]
    PARTITION --> OS["Install Ubuntu Server"]
    OS --> CONFIG["Configure Users and SSH"]
    CONFIG --> PACKAGES["Install Guest Packages"]
    PACKAGES --> REBOOT["Reboot"]
    REBOOT --> READY["Development VM Ready"]
```

### 5.2. Create the Infrastructure Configuration Directory

Create a dedicated directory for the autoinstall configuration:

```bash
sudo mkdir -p /opt/libvirt/images/dev/autoinstall

sudo chmod 700 /opt/libvirt/images/dev/autoinstall
```

This directory contains sensitive configuration information, including the
generated password hash.

### 5.3. Generate an SSH Key

Generate a dedicated SSH key for the development VM:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

ssh-keygen \
  -t ed25519 \
  -a 64 \
  -f ~/.ssh/id_ed25519 \
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

The public key will be included in the autoinstall configuration.

Never copy or share the private key.

### 5.4. Generate a Password Hash

Generate a SHA-512 crypt password hash:

```bash
openssl passwd -6
```

Enter the desired password when prompted.

Copy the generated hash into the autoinstall configuration.

The password can be used for local console authentication and `sudo`. SSH
password authentication will remain disabled.

### 5.5. Create the User Data Configuration

Create the `user-data` file:

```bash
sudo nvim /opt/libvirt/images/dev/autoinstall/user-data
```

Insert the following configuration.

Replace:

- `REPLACE_WITH_PASSWORD_HASH` with the generated password hash.
- `REPLACE_WITH_SSH_PUBLIC_KEY` with the complete SSH public key.

#### Attach Without Wiping

```yaml
#cloud-config
autoinstall:
  version: 1

  # -------------------------------------
  # Regional Configuration
  # -------------------------------------

  locale: en_AU.UTF-8

  keyboard:
    layout: us

  timezone: Australia/Melbourne

  # -------------------------------------
  # Installer Configuration
  # -------------------------------------

  refresh-installer:
    update: false

  interactive-sections: []

  # -------------------------------------
  # User Configuration
  # -------------------------------------

  identity:
    hostname: dev
    realname: Development User
    username: cmamon
    password: 'REPLACE_WITH_PASSWORD_HASH'

  # -------------------------------------
  # SSH Configuration
  # -------------------------------------

  ssh:
    install-server: true
    allow-pw: false

    authorized-keys:
      - 'REPLACE_WITH_SSH_PUBLIC_KEY'

  # -------------------------------------
  # Storage Configuration
  # -------------------------------------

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
        match:
          serial: dev-os
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: false

      # EFI system partition (1 GiB)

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

      # Root partition (remaining SSD space)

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
      # Persistent user data - DO NOT WIPE
      # =====================================

      - id: disk-hdd
        type: disk
        match:
          serial: dev-data
        ptable: gpt
        preserve: true
        grub_device: false

      - id: partition-home
        type: partition
        device: disk-hdd
        number: 1
        size: -1
        preserve: true

      - id: format-home
        type: format
        volume: partition-home
        fstype: ext4
        preserve: true

      - id: mount-home
        type: mount
        device: format-home
        path: /home

  # -------------------------------------
  # Guest Packages
  # -------------------------------------

  packages:
    - qemu-guest-agent

  # -------------------------------------
  # System Services
  # -------------------------------------

  late-commands:
    - curtin in-target -- systemctl enable qemu-guest-agent

  # -------------------------------------
  # Installation Completion
  # -------------------------------------

  shutdown: reboot
```

#### Wipe Both Virtual Disks

```yaml
#cloud-config
autoinstall:
  version: 1

  # -------------------------------------
  # Regional Configuration
  # -------------------------------------

  locale: en_AU.UTF-8

  keyboard:
    layout: us

  timezone: Australia/Melbourne

  # -------------------------------------
  # Installer Configuration
  # -------------------------------------

  refresh-installer:
    update: false

  interactive-sections: []

  # -------------------------------------
  # User Configuration
  # -------------------------------------

  identity:
    hostname: dev
    realname: Development User
    username: cmamon
    password: 'REPLACE_WITH_PASSWORD_HASH'

  # -------------------------------------
  # SSH Configuration
  # -------------------------------------

  ssh:
    install-server: true
    allow-pw: false

    authorized-keys:
      - 'REPLACE_WITH_SSH_PUBLIC_KEY'

  # -------------------------------------
  # Storage Configuration
  # -------------------------------------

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
        match:
          serial: dev-os
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: false

      # EFI system partition (1 GiB)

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

      # Root partition (remaining SSD space)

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
      # WARNING: EXISTING DATA WILL BE ERASED
      # =====================================

      - id: disk-hdd
        type: disk
        match:
          serial: dev-data
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: false

      # Home partition (entire virtual HDD)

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

  # -------------------------------------
  # Guest Packages
  # -------------------------------------

  packages:
    - qemu-guest-agent

  # -------------------------------------
  # System Services
  # -------------------------------------

  late-commands:
    - curtin in-target -- systemctl enable qemu-guest-agent

  # -------------------------------------
  # Installation Completion
  # -------------------------------------

  shutdown: reboot
```

### 5.6. Create the Metadata Configuration

Create the `meta-data` file:

```bash
sudo nvim /opt/libvirt/images/dev/autoinstall/meta-data
```

Insert the following configuration:

```yaml
instance-id: dev
local-hostname: dev
```

### 5.7. Secure the Configuration Files

Restrict access to the autoinstall configuration files:

```bash
sudo chmod 600 \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

Verify the permissions:

```bash
sudo ls -la /opt/libvirt/images/dev/autoinstall/
```

### 5.8. Generate the Cloud-init Seed ISO

Generate the NoCloud seed ISO:

```bash
sudo cloud-localds \
  /var/lib/libvirt/images/dev/seed.iso \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

Restrict access while allowing the QEMU process to read the image:

```bash
sudo chown root:kvm /var/lib/libvirt/images/dev/seed.iso
sudo chmod 640 /var/lib/libvirt/images/dev/seed.iso
```

Verify the generated ISO:

```bash
ls -lh /var/lib/libvirt/images/dev/seed.iso
```

The seed ISO contains the autoinstall configuration and should be treated as a
sensitive infrastructure artifact.

______________________________________________________________________

## 6. Create the Development Virtual Machine

### 6.1. Provision the VM

Run the following command on the host:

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
  --disk path=/var/lib/libvirt/images/dev/system.qcow2,size=64,format=qcow2,bus=virtio,discard=unmap,cache=none,serial=dev-os \
  --disk path=/home/libvirt/images/dev/storage.qcow2,size=500,format=qcow2,bus=virtio,cache=none,serial=dev-data \
  --disk path=/var/lib/libvirt/images/dev/seed.iso,device=cdrom,readonly=on \
  --location /var/lib/libvirt/images/iso/ubuntu-26.04.1-live-server-amd64.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  --network network=default,model=virtio \
  --graphics spice,listen=none \
  --video virtio \
  --channel unix,target.type=virtio,target.name=org.qemu.guest_agent.0 \
  --console pty,target.type=serial \
  --extra-args "autoinstall console=tty0 console=ttyS0,115200n8" \
  --noautoconsole
```

The command creates the virtual disk images if they do not already exist,
configures the virtual hardware and starts the automated Ubuntu Server
installation.

### 6.2. Monitor the Installation

Inspect the virtual machine state:

```bash
sudo virsh --connect qemu:///system list --all
```

Connect to the serial console:

```bash
sudo virsh --connect qemu:///system console dev
```

To disconnect from the serial console, press:

```text
Ctrl + ]
```

Alternatively, launch Virtual Machine Manager:

```bash
virt-manager --connect qemu:///system
```

Select the `dev` virtual machine and open its console.

### 6.3. Virtual Hardware Configuration

```mermaid
flowchart TB
    subgraph VM["Development Virtual Machine"]
        Q35["Q35 Virtual Motherboard"]
        UEFI["OVMF UEFI Firmware"]

        CPU["6 vCPUs - Host Passthrough"]
        MEMORY["16 GiB RAM"]

        DISK1["VirtIO Disk - 64 GiB"]
        DISK2["VirtIO Disk - 500 GiB"]

        NIC["VirtIO Network Adapter"]
        VIDEO["VirtIO Display Adapter"]
        AGENT["QEMU Guest Agent Channel"]
        SERIAL["Serial Console"]

        UEFI --> Q35

        Q35 --> CPU
        Q35 --> MEMORY
        Q35 --> DISK1
        Q35 --> DISK2
        Q35 --> NIC
        Q35 --> VIDEO
        Q35 --> AGENT
        Q35 --> SERIAL
    end

    DISK1 --> SSD["Host SSD"]
    DISK2 --> HDD["Host HDD"]
    NIC --> NAT["libvirt NAT Network"]
    VIDEO --> SPICE["SPICE Console"]
    AGENT --> LIBVIRT["libvirt"]
```

### 6.4. Remove the Installation Seed Media

Once Ubuntu has successfully installed and booted from its system disk, inspect
the attached devices:

```bash
sudo virsh --connect qemu:///system domblklist dev --details
```

Identify the CD-ROM target containing `seed.iso`.

Eject the seed ISO using the identified target:

```bash
sudo virsh --connect qemu:///system change-media \
  dev <CDROM_TARGET> \
  --eject \
  --live \
  --config
```

Replace `<CDROM_TARGET>` with the actual device target.

Do not eject the seed ISO while the installation is still running.

### 6.5. Enable Automatic VM Startup (Optional)

Configure the VM to start automatically when the host boots:

```bash
sudo virsh --connect qemu:///system autostart dev
```

Disable automatic startup if required:

```bash
sudo virsh --connect qemu:///system autostart dev --disable
```

______________________________________________________________________

## 7. Network and SSH Configuration

### 7.1. Retrieve the VM IP Address

Retrieve the IPv4 address assigned by the libvirt DHCP server:

```bash
sudo virsh --connect qemu:///system domifaddr dev \
  --source lease
```

To retrieve only the IP address:

```bash
sudo virsh --connect qemu:///system domifaddr dev \
  --source lease \
  | awk '$3 == "ipv4" {split($4,a,"/"); print a[1]; exit}'
```

Alternatively, once the QEMU guest agent is running:

```bash
sudo virsh --connect qemu:///system domifaddr dev \
  --source agent
```

If no IP address is returned, verify that the VM has completed its installation
and that its network interface is active.

### 7.2. Connect to the VM

Connect using the dedicated SSH key:

```bash
ssh \
  -i ~/.ssh/id_ed25519 \
  cmamon@<VM_IP_ADDRESS>
```

Replace `<VM_IP_ADDRESS>` with the address retrieved from libvirt.

### 7.3. Configure SSH on the Host

Create a modular SSH configuration directory:

```bash
mkdir -p ~/.ssh/conf.d

chmod 700 ~/.ssh
chmod 700 ~/.ssh/conf.d
```

Edit the main SSH configuration:

```bash
nvim ~/.ssh/config
```

Ensure that the following directive appears before any general `Host *`
configuration:

```sshconfig
Include ~/.ssh/conf.d/*.conf
```

Preserve any existing SSH configuration.

Retrieve the development VM IP address:

```bash
dev_ip_address=$(
  sudo virsh --connect qemu:///system domifaddr dev \
    --source lease \
    | awk '$3 == "ipv4" {split($4,a,"/"); print a[1]; exit}'
)
```

Generate the development machine's SSH configuration:

```bash
if [ -n "$dev_ip_address" ]; then
  cat > ~/.ssh/conf.d/dev.conf << EOF
Host dev
    HostName $dev_ip_address
    User cmamon
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
EOF
else
  echo "Unable to determine the development VM IP address." >&2
fi
```

Secure the SSH configuration:

```bash
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/conf.d/dev.conf
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Connect to the development machine using its SSH alias:

```bash
ssh dev
```

### 7.4. SSH Connection Architecture

```mermaid
sequenceDiagram
    participant User as Developer
    participant SSH as Host SSH Client
    participant Config as SSH Configuration
    participant Network as libvirt Network
    participant VM as Development VM

    User->>SSH: ssh dev
    SSH->>Config: Resolve dev alias
    Config-->>SSH: IP address, username and identity file
    SSH->>Network: Establish SSH connection
    Network->>VM: Forward connection
    VM-->>SSH: Request authentication
    SSH->>VM: Authenticate using SSH key
    VM-->>User: Remote shell
```

### 7.5. Configure a Persistent IP Address (Optional)

The default libvirt network uses DHCP. The assigned IP address may change if the
VM or its network interface is recreated.

To avoid repeatedly updating the SSH configuration, configure a DHCP reservation
in libvirt.

Retrieve the VM's MAC address:

```bash
sudo virsh --connect qemu:///system domiflist dev
```

Inspect existing DHCP leases and network configuration:

```bash
sudo virsh --connect qemu:///system net-dhcp-leases default

sudo virsh --connect qemu:///system net-dumpxml default
```

Add a DHCP reservation using an available address within the configured network
subnet:

```bash
sudo virsh --connect qemu:///system net-update default \
  add-last ip-dhcp-host \
  '<host mac="REPLACE_WITH_MAC" name="dev" ip="REPLACE_WITH_IP"/>' \
  --live \
  --config
```

Replace the MAC address and IP address placeholders with the appropriate values.

Ensure that the chosen IP address does not conflict with another device.

Renew the guest's DHCP lease or restart the VM, then update the SSH
configuration with the reserved address.

______________________________________________________________________

## 8. Ghostty Terminal Configuration

When connecting to the development VM using Ghostty, the guest may not have the
required terminal information installed.

### 8.1. Install the Ghostty Terminfo Definition

Run the following command on the host:

```bash
infocmp -x xterm-ghostty | ssh dev 'tic -x -'
```

This exports the host's Ghostty terminfo definition and compiles it on the
development VM.

Verify the terminal definition:

```bash
ssh dev 'infocmp xterm-ghostty'
```

### 8.2. Enable Coloured Bash Prompts

Connect to the development machine:

```bash
ssh dev
```

Edit the guest's Bash configuration:

```bash
nvim ~/.bashrc
```

Locate the terminal colour detection configuration and update it:

```bash
# Enable a coloured prompt for supported terminals.

case "$TERM" in
    xterm-color|*-256color|*ghostty)
        color_prompt=yes
        ;;
esac
```

Reload the Bash configuration:

```bash
source ~/.bashrc
```

______________________________________________________________________

## 9. Waypipe Configuration

### 9.1. Overview

Waypipe enables graphical Wayland applications running inside the development
virtual machine to be displayed directly on the host.

This removes the need for a full desktop environment or dedicated physical GPU
inside the VM.

Applications execute on the guest, while their windows are presented through the
host's Wayland compositor.

### 9.2. Waypipe Architecture

```mermaid
flowchart LR
    subgraph HOST["Pop!_OS Host"]
        USER["Keyboard and Mouse"]
        DISPLAY["Physical Display"]
        COMPOSITOR["Wayland Compositor"]
        CLIENT["Waypipe Client"]

        USER --> COMPOSITOR
        COMPOSITOR --> DISPLAY
        COMPOSITOR <--> CLIENT
    end

    subgraph NETWORK["Transport"]
        SSH["Encrypted SSH Connection"]
    end

    subgraph VM["Development VM"]
        SERVER["Waypipe Server"]
        APP["Wayland Application"]
        CPU["Software Rendering"]
        STORAGE["Guest Application Data"]

        SERVER <--> APP
        CPU --> APP
        APP <--> STORAGE
    end

    CLIENT <-->|Wayland Protocol and Buffers| SSH
    SSH <--> SERVER
```

### 9.3. Install Waypipe

Install Waypipe on the host:

```bash
sudo apt update
sudo apt install -y waypipe
```

Install Waypipe on the development VM:

```bash
ssh -t dev 'sudo apt update && sudo apt install -y waypipe'
```

Verify the installation on the host:

```bash
waypipe --version
```

Verify the installation on the guest:

```bash
ssh dev 'waypipe --version'
```

### 9.4. Verify the Host Wayland Session

Waypipe requires a functioning Wayland compositor on the host.

Verify the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Expected output:

```text
wayland
```

Verify the Wayland display socket:

```bash
echo "$WAYLAND_DISPLAY"
```

### 9.5. Install a Test Application

Install a lightweight Wayland-compatible graphical application on the
development VM:

```bash
ssh -t dev 'sudo apt install -y weston'
```

### 9.6. Launch a Remote Graphical Application

Run the following command on the host:

```bash
waypipe --no-gpu ssh dev weston-terminal
```

A terminal window should appear on the host, while the application itself
executes inside the development virtual machine.

The `--no-gpu` option disables Waypipe's GPU buffer handling, which is
appropriate for a VM without dedicated GPU passthrough.

### 9.7. Software Rendering

Some applications may attempt to initialise hardware-accelerated graphics even
when a physical GPU is unavailable.

For applications using Mesa/OpenGL, software rendering can be requested
explicitly:

```bash
waypipe --no-gpu ssh dev \
  env LIBGL_ALWAYS_SOFTWARE=1 <application>
```

Replace `<application>` with the required application executable.

Application-specific graphics settings may also be necessary.

### 9.8. Create a Waypipe Shell Function (Optional)

To simplify launching remote graphical applications, add the following function
to the host's `~/.bashrc`:

```bash
devgui() {
    waypipe --no-gpu ssh dev "$@"
}
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Graphical applications can now be launched using:

```bash
devgui weston-terminal
```

Or:

```bash
devgui <application>
```

### 9.9. Remote Application Lifecycle

```mermaid
sequenceDiagram
    participant User as Developer
    participant Host as Host Waypipe Client
    participant SSH as SSH Connection
    participant Guest as Guest Waypipe Server
    participant App as Guest Application
    participant Display as Host Wayland Compositor

    User->>Host: devgui application
    Host->>SSH: Establish connection
    SSH->>Guest: Start Waypipe server
    Guest->>App: Launch application
    App->>Guest: Wayland surfaces and buffers
    Guest->>Host: Forward display data over SSH
    Host->>Display: Present application window
    Display-->>Host: Keyboard and pointer events
    Host-->>Guest: Forward input events
    Guest-->>App: Deliver input
```

______________________________________________________________________

## 10. Post-installation Validation

### 10.1. Verify Guest Storage

Connect to the development VM:

```bash
ssh dev
```

Inspect the virtual block devices:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINTS
```

Expected partition layout:

```text
vda          64G disk
├─vda1        1G part vfat          /boot/efi
└─vda2      ~63G part ext4 dev-root /
vdb         500G disk
└─vdb1     ~500G part ext4 dev-home /home
```

Verify the mounted filesystems:

```bash
df -hT
```

Verify the root and home filesystems independently:

```bash
findmnt /
findmnt /home
findmnt /boot/efi
```

### 10.2. Verify CPU and Memory Allocation

```bash
lscpu
```

```bash
free -h
```

### 10.3. Verify UEFI Boot

```bash
test -d /sys/firmware/efi \
  && echo "UEFI boot enabled" \
  || echo "Legacy BIOS boot"
```

### 10.4. Verify the QEMU Guest Agent

Run on the guest:

```bash
systemctl status qemu-guest-agent
```

If the guest agent is not running:

```bash
sudo systemctl start qemu-guest-agent
```

Run on the host to verify communication:

```bash
sudo virsh --connect qemu:///system qemu-agent-command \
  dev '{"execute":"guest-ping"}'
```

Expected response:

```json
{"return":{}}
```

### 10.5. Update the Guest Operating System

Run on the development VM:

```bash
sudo apt update
sudo apt upgrade -y
```

Reboot if required:

```bash
sudo reboot
```

______________________________________________________________________

## 11. Virtual Machine Management

All commands in this section are executed on the host.

### 11.1. List Virtual Machines

```bash
sudo virsh --connect qemu:///system list --all
```

### 11.2. Start the VM

```bash
sudo virsh --connect qemu:///system start dev
```

### 11.3. Shut Down the VM

```bash
sudo virsh --connect qemu:///system shutdown dev
```

### 11.4. Reboot the VM

```bash
sudo virsh --connect qemu:///system reboot dev
```

### 11.5. Forcefully Stop the VM

```bash
sudo virsh --connect qemu:///system destroy dev
```

> **Warning:** This is equivalent to abruptly disconnecting a physical machine's
> power supply. Only use it when a graceful shutdown fails.

This command stops the VM but does not delete its virtual disks.

### 11.6. Inspect the VM Configuration

```bash
sudo virsh --connect qemu:///system dominfo dev
```

Inspect the complete libvirt XML configuration:

```bash
sudo virsh --connect qemu:///system dumpxml dev
```

### 11.7. Inspect Attached Storage

```bash
sudo virsh --connect qemu:///system domblklist dev --details
```

### 11.8. Inspect Network Interfaces

```bash
sudo virsh --connect qemu:///system domiflist dev
```

### 11.9. Inspect Virtual Machine State

```bash
sudo virsh --connect qemu:///system domstate dev
```

### 11.10. Virtual Machine Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Provisioning

    Provisioning --> Running: Installation completed

    Running --> ShutOff: virsh shutdown
    Running --> ShutOff: virsh destroy
    Running --> Running: virsh reboot

    Running --> Paused: virsh suspend
    Paused --> Running: virsh resume

    ShutOff --> Running: virsh start
    ShutOff --> Undefined: virsh undefine

    Undefined --> [*]
```

______________________________________________________________________

## 12. Remove the Development Virtual Machine

### 12.1. Overview

Removing the virtual machine is a destructive operation.

The VM consists of several independent components:

- libvirt domain configuration.
- SSD-backed system disk.
- HDD-backed storage disk.
- UEFI NVRAM.
- Cloud-init seed ISO.
- Autoinstall configuration.
- Host SSH configuration and keys.

The autoinstall configuration and SSH keys can optionally be retained to allow
the VM to be recreated later.

> **Warning:** Deleting `storage.qcow2` permanently deletes the guest's `/home`
> filesystem, including development projects, repositories and user
> configuration files.

### 12.2. Inspect the Attached Virtual Disks

Inspect all attached storage devices:

```bash
sudo virsh --connect qemu:///system domblklist dev --details
```

Verify that the writable disk images correspond to:

```text
/var/lib/libvirt/images/dev/system.qcow2
/home/libvirt/images/dev/storage.qcow2
```

Do not continue if unexpected or shared storage devices are attached.

### 12.3. Shut Down the Virtual Machine

Request a graceful shutdown:

```bash
sudo virsh --connect qemu:///system shutdown dev
```

Confirm that the VM has stopped:

```bash
sudo virsh --connect qemu:///system domstate dev
```

Expected output:

```text
shut off
```

### 12.4. Remove the VM Configuration

Remove the libvirt domain, UEFI NVRAM and snapshot metadata:

```bash
sudo virsh --connect qemu:///system undefine dev \
  --nvram \
  --snapshots-metadata
```

This removes the VM definition without automatically deleting the virtual disk
images.

### 12.5. Remove the Virtual Disk Images

Verify that the images are no longer used by another virtual machine.

Delete the explicitly identified disk images:

```bash
sudo rm -i -- \
  /var/lib/libvirt/images/dev/system.qcow2 \
  /home/libvirt/images/dev/storage.qcow2
```

Remove the generated seed ISO:

```bash
sudo rm -i -- /var/lib/libvirt/images/dev/seed.iso
```

The `-i` option requires confirmation before each file is deleted.

Explicitly deleting the known disk images avoids accidentally removing unrelated
or shared storage.

### 12.6. Remove Empty Storage Directories

```bash
sudo rmdir /var/lib/libvirt/images/dev
sudo rmdir /home/libvirt/images/dev
```

Using `rmdir` rather than `rm -rf` is intentional. The command refuses to remove
directories containing unexpected files.

### 12.7. Remove SSH Configuration (Optional)

Remove the development VM's SSH configuration:

```bash
rm -i ~/.ssh/conf.d/dev.conf
```

If the VM will be recreated, retain the dedicated SSH key pair:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

If the VM has been recreated and its SSH host key has changed, verify the new
host identity before removing the obsolete known-hosts entry.

### 12.8. Remove the Autoinstall Configuration (Optional)

If the VM will not be recreated, remove the autoinstall configuration:

```bash
sudo rm -i -- \
  /opt/libvirt/images/dev/autoinstall/user-data \
  /opt/libvirt/images/dev/autoinstall/meta-data
```

Remove the empty directories:

```bash
sudo rmdir /opt/libvirt/images/dev/autoinstall
sudo rmdir /opt/libvirt/images/dev
```

The Ubuntu installation ISO can be retained for provisioning other VMs.

### 12.9. Decommissioning Workflow

```mermaid
flowchart TD
    START["Decommission Development VM"]
    INSPECT["Inspect Attached Storage"]
    BACKUP{"Required Data Backed Up?"}
    SAVE["Back Up Required Data"]
    SHUTDOWN["Gracefully Shut Down VM"]
    STATE{"VM Stopped?"}
    WAIT["Check VM State"]
    UNDEFINE["Remove Domain and NVRAM"]
    DELETE["Delete Identified Virtual Disks"]
    SEED["Remove Seed ISO"]
    DIRS["Remove Empty Directories"]
    REUSE{"Recreate VM Later?"}
    KEEP["Retain Autoinstall and SSH Keys"]
    CLEAN["Remove Unneeded Configuration"]
    END["Decommissioning Complete"]

    START --> INSPECT
    INSPECT --> BACKUP

    BACKUP -->|No| SAVE
    SAVE --> BACKUP

    BACKUP -->|Yes| SHUTDOWN
    SHUTDOWN --> STATE

    STATE -->|No| WAIT
    WAIT --> STATE

    STATE -->|Yes| UNDEFINE
    UNDEFINE --> DELETE
    DELETE --> SEED
    SEED --> DIRS
    DIRS --> REUSE

    REUSE -->|Yes| KEEP
    REUSE -->|No| CLEAN

    KEEP --> END
    CLEAN --> END
```

______________________________________________________________________

## 13. Command Reference

### Host Commands

| Operation             | Command                                  |
| --------------------- | ---------------------------------------- |
| Verify KVM            | `kvm-ok`                                 |
| List VMs              | `virsh list --all`                       |
| Start VM              | `virsh start dev`                        |
| Stop VM               | `virsh shutdown dev`                     |
| Reboot VM             | `virsh reboot dev`                       |
| Force stop VM         | `virsh destroy dev`                      |
| Pause VM              | `virsh suspend dev`                      |
| Resume VM             | `virsh resume dev`                       |
| VM state              | `virsh domstate dev`                     |
| VM information        | `virsh dominfo dev`                      |
| VM XML                | `virsh dumpxml dev`                      |
| VM IP address         | `virsh domifaddr dev`                    |
| VM storage            | `virsh domblklist dev --details`         |
| VM network            | `virsh domiflist dev`                    |
| Serial console        | `virsh console dev`                      |
| Enable autostart      | `virsh autostart dev`                    |
| Disable autostart     | `virsh autostart dev --disable`          |
| SSH connection        | `ssh dev`                                |
| Graphical application | `waypipe --no-gpu ssh dev <application>` |

The abbreviated `virsh` commands assume that `LIBVIRT_DEFAULT_URI` is configured
as `qemu:///system` and that the current user has the required permissions.

### Guest Commands

| Operation          | Command                                  |
| ------------------ | ---------------------------------------- |
| Inspect storage    | `lsblk`                                  |
| Filesystem usage   | `df -hT`                                 |
| Inspect mounts     | `findmnt`                                |
| Memory usage       | `free -h`                                |
| CPU information    | `lscpu`                                  |
| Network interfaces | `ip addr`                                |
| Guest agent status | `systemctl status qemu-guest-agent`      |
| Update packages    | `sudo apt update && sudo apt upgrade -y` |
| Reload Bash        | `source ~/.bashrc`                       |

______________________________________________________________________

## 14. References

- [Ubuntu Releases](https://releases.ubuntu.com/)
- [Ubuntu Autoinstall Documentation](https://canonical-subiquity.readthedocs-hosted.com/en/latest/)
- [Ubuntu Autoinstall Configuration Reference](https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html)
- [Cloud-init Documentation](https://cloudinit.readthedocs.io/)
- [libvirt Documentation](https://libvirt.org/docs.html)
- [QEMU Documentation](https://www.qemu.org/docs/master/)
- [Virt-install Documentation](https://manpages.debian.org/unstable/virtinst/virt-install.1.en.html)
- [Waypipe Documentation](https://manpages.debian.org/unstable/waypipe/waypipe.1.en.html)
- [Ghostty Documentation](https://ghostty.org/docs)
