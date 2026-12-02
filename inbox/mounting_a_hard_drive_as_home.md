# Mounting a hard drive directly at `/home`

This is for a fresh Linux install with one user and no home files to keep. It
assumes the new drive already has an **ext4 partition**; these steps do not
partition or format it.

Mounting the partition at `/home` hides the old home directories without
deleting them or reclaiming their space. The user account still exists, but
you’ll need to create its home directory on the new filesystem. No temporary
mount or file copy is needed.

## 1. Identify the partition

Work from the installed system’s recovery shell with the normal user logged out
and the root filesystem writable.

```bash
lsblk -f
findmnt --mountpoint /home
```

Note the new ext4 partition’s filesystem UUID. If `findmnt` prints nothing,
`/home` is not currently a separate mount.

## 2. Update `/etc/fstab`

`/etc/fstab` tells Linux what to mount at boot. Back it up before editing:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Add this line with the UUID from `lsblk -f`. If there’s already a `/home` entry,
replace it rather than adding another:

```fstab
UUID=your-filesystem-uuid  /home  ext4  defaults  0  2
```

`defaults` uses the standard mount options, `0` disables legacy `dump` backups,
and `2` puts this filesystem after the root filesystem in the boot-time check
order.

## 3. Mount and verify

```bash
sudo findmnt --verify --verbose
```

Resolve any errors before continuing. If `/home` is already a separate mount,
run `sudo umount /home` first. If that fails, stop rather than forcing it.

```bash
sudo mount /home
findmnt --mountpoint /home
```

Confirm the output shows the new partition mounted at `/home` before creating
the user’s directory.

## 4. Create the user’s new home

Replace `alice` with the actual login name. This assumes the account’s
configured home is `/home/<username>`; you can check it with
`getent passwd alice`.

```bash
login=alice
sudo install -d -m 700 -o "$login" -g "$(id -gn "$login")" "/home/$login"
```

This creates an empty, private home directory owned by the user. If you want the
default starter files from `/etc/skel`, use `sudo mkhomedir_helper "$login"`
**instead of** `install`, if the helper is available.

Reboot and test logging in. If the new mount causes problems, restore the
backed-up `/etc/fstab` from recovery and reboot to return to the previous setup.
