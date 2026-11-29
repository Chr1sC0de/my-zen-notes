# KVM Setup

## Install KVM packages

```bash
sudo apt install -y qemu-kvm \
  libvirt-daemon-system \
  libvirt-clients \
  virt-manager \
  virtinst \
  ovmf \
  swtpm \
  cpu-checker
```

Check that the kvm can be used,

```bash
kvm-ok
```

## VM Setup, SSD Boot and HDD storage 

### Dev Machine

#### Create the Machine

Here we go over the setup of a dev machine. On our machine we have an ssd and a hdd. For the case of the hdd it has been directly mounted to `/home`.

Download the latest ubuntu server iso, as of writing the latest distribution is `resolute`,

```bash
sudo mkdir -p /var/lib/libvirt/images/{iso,dev}

sudo curl --fail -LO \
  --output-dir /var/lib/libvirt/images/iso \
  https://releases.ubuntu.com/resolute/ubuntu-26.04.1-live-server-amd64.iso
```

Prepare th storage directories,
```bash
sudo mkdir -p /home/libvirt/images/dev
```

Validate the directories reside on on the desired storage devices,
```bash
findmnt -T /var/lib/libvirt/images/iso
findmnt -T /var/lib/libvirt/images/dev
findmnt -T /home/libvirt/images/dev
```

We want to automate the process so we'll use `cloud-image-utils`  fully automate the setup. On the host run,

```bash
sudo apt install -y cloud-image-utils openssl
``` 

create the infrastructure configuration directory

```bash
sudo mkdir -p /opt/libvirt/images/dev/autoinstall
sudo chmod 700 /opt/libvrt/images/dev/autoinstall
```

generate an ssh key

```bash
ssh-keygen -t ed25519 \
  -f ~/.ssh/id_ed25519_dev
```

create an encrypted password

```bash
openssl passwd -6
```

create the `user-data`
```
sudo mkdir -p /opt/libvrt/images/dev/autoinstall/
sudo nvim /opt/libvrt/images/dev/autoinstall/user-data
```


and paste the following,
```yaml
#cloud-config
autoinstall:
  version: 1

  locale: en_AU.UTF-8

  keyboard:
    layout: us

  timezone: Australia/Melbourne

  refresh-installer:
    update: false

  interactive-sections: []

  identity:
    hostname: dev
    realname: Development User
    username: cmamon
    password: 'REPLACE_WITH_PASSWORD_HASH'

  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - 'REPLACE_WITH_SSH_PUBLIC_KEY'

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
        
  packages:
    - qemu-guest-agent

  shutdown: reboot
```

create the `meta-data`

```
sudo nvim /opt/libvrt/images/dev/autoinstall/meta-data
```

and paste the following

```yaml
instance-id: dev
local-hostname: dev
```

secure the files

```bash
chmod 600 /opt/vm-infrastructure/dev/autoinstall/user-data
chmod 600 /opt/vm-infrastructure/dev/autoinstall/meta-data
```

generate the see iso
```bash
sudo cloud-localds \
  /var/lib/libvirt/images/dev/seed.iso \
  /opt/libvrt/images/dev/autoinstall/user-data \
  /opt/libvrt/images/dev/autoinstall/meta-data
```
now setup the vm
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
  --channel unix,target.type=virtio,target.name=org.qemu.guest_agent.0 \
  --console pty,target.type=serial \
  --extra-args "autoinstall console=tty0 console=ttyS0,115200n8" \
  --noautoconsole
```

If we're using the ghostty terminal we might have to setup the config

```bash
infocmp -x xterm-ghostty | ssh cmamon@<vm ip address> 'tic -x -'
```

update the .bashrc to colorize based off of ghostty,

```bash
# set a fancy prompt (non-color, unless we know we "want" color), should be around line 40ish
case "$TERM" in
    xterm-color|*-256color|*ghostty) color_prompt=yes;;
esac
```

we can get the ipaddress of the machine using the following,

```bash
sudo virsh domifaddr dev
```

use our provisioning scripts to setup the following
```bash
cat > /target/etc/ssh/sshd_config.d/10-dev.conf <<'EOF'
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowAgentForwarding no
AllowTcpForwarding local
X11Forwarding yes
X11UseLocalhost yes
MaxAuthTries 3
EOF
```

#### Delete the machine

Run these commands on your Pop!_OS host.

First, inspect the attached virtual disks:

```bash
sudo virsh domblklist dev --details
```


Shut down the VM:

```bash
sudo virsh shutdown dev
```


Confirm it is stopped:

```bash
sudo virsh domstate dev
```


Then delete the VM, its virtual disks and UEFI NVRAM:
```bash
sudo virsh undefine dev \
  --remove-all-storage \
  --nvram \
  --snapshots-metadata
```


Warning: This permanently deletes the associated writable virtual disk images, including everything stored in the guest's /home and /data.

Remove any remaining directories
 
If the directories are empty, clean them up:

```bash
sudo rmdir /var/lib/libvirt/images/dev
sudo rmdir /home/libvirt/images/dev
```

Using rmdir rather than rm -rf is intentional. It will refuse to delete directories containing unexpected files.

If libvirt cannot remove an unmanaged disk image, inspect the directory contents before manually deleting the remaining image.

#### Setting Up SSH

On the host machine setup the ssh keys 

```bash
ssh-keygen -t ed25519 -a 64
```