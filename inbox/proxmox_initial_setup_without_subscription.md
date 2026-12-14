# Initial Proxmox VE setup without a subscription

For a fresh Proxmox VE 9 host in a homelab, switch from the subscription-only
Enterprise repository to the official `pve-no-subscription` repository before
updating. Proxmox recommends Enterprise for production; packages in the
no-subscription repository are not tested and validated as extensively.

## 1. Check the host version and repositories

Run these commands as `root` in the Proxmox **node shell**, not inside a VM or
container:

```sh
pveversion
. /etc/os-release && printf '%s\n' "$VERSION_CODENAME"
grep -nE '^[[:space:]]*(deb |URIs:|Suites:|Components:|Enabled:)' \
  /etc/apt/sources.list /etc/apt/sources.list.d/*.list \
  /etc/apt/sources.list.d/*.sources 2>/dev/null
```

Proxmox VE **9** uses Debian **`trixie`**. Confirm the host matches before
continuing. Do not change the Debian suite to perform a major upgrade.

## 2. Switch repositories

You can also do this in the web UI: select the **node → Updates →
Repositories**, disable **Enterprise**, and add **No-Subscription** if it isn't
already enabled. Keep the Debian base, updates, and security repositories
enabled.

If the host doesn't use Ceph, disable any enabled Ceph Enterprise entry too; it
can cause `401 Unauthorized` even after the PVE repository is fixed. If the host
**does** use Ceph, follow the official repository guide to switch to the
no-subscription channel for your installed Ceph release. Don't change Ceph
releases as part of this setup.

Edit `/etc/apt/sources.list.d/pve-enterprise.sources` and add `Enabled: no`
inside the Enterprise stanza (or change `Enabled: yes` to `Enabled: no`). If
present and unused, disable the Ceph Enterprise stanza the same way; inspect the
actual filename in the repository listing.

If `pve-no-subscription` isn't already configured, create its source file:

```sh
tee /etc/apt/sources.list.d/proxmox.sources >/dev/null <<'APT'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
APT
```

If `proxmox.sources` already exists, inspect and edit it instead of overwriting
it. If the no-subscription stanza already exists but is disabled, enable it
rather than adding a duplicate.

## 3. Refresh, review, and update

```sh
apt update
apt-cache policy proxmox-ve pve-manager
apt -s full-upgrade
```

Check that `apt update` finishes without repository or signature errors and that
the expected no-subscription source appears in the policy output. If the
simulation proposes removing `proxmox-ve`, stop and check your sources. Once the
preview looks right, apply the update:

```sh
apt full-upgrade
```

If a new kernel was installed, reboot when guest downtime is acceptable (shut
down or migrate running guests first). After reconnecting, verify the running
kernel and Proxmox version:

```sh
uname -r
pveversion
```

The web UI may still show the no-subscription notice. That doesn't mean updates
failed, and there's no need to patch the UI or run a third-party setup script.

## References

- [Official package repository guide](https://pve.proxmox.com/wiki/Package_Repositories)
  — PVE and Ceph repository entries and signing keys.
- [Proxmox VE system administration guide](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html)
  — host maintenance and updates.
