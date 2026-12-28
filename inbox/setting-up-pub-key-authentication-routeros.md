# Set up SSH keys on RouterOS

Start with SSH access as `admin`. Replace `192.168.88.1` with your router’s IP.
**Keep your admin session open until both keys work.**

## Generate and upload the keys

Use separate keys for `admin` and `pyinfra`. If you already have a key, skip its
`ssh-keygen` command and use its filename below.

```sh
ssh-keygen -t ed25519 -f ~/.ssh/routeros-admin
ssh-keygen -t ed25519 -f ~/.ssh/routeros-pyinfra
scp ~/.ssh/routeros-admin.pub ~/.ssh/routeros-pyinfra.pub admin@192.168.88.1:
ssh admin@192.168.88.1
```

Upload only the `.pub` files. If automation runs on another machine, generate
and upload the `pyinfra` key from there so the private key stays on the runner.
If `scp` reports an SFTP subsystem error, retry with `scp -O`.

## Create the automation user and import both keys

At the RouterOS prompt, replace the password placeholder with a random password.
The `pyinfra` group can change router settings but can’t manage users. For
read-only checks, omit `write`.

```routeros
/user ssh-keys import public-key-file=routeros-admin.pub user=admin
/user group add name=pyinfra policy=ssh,read,write
/user add name=pyinfra group=pyinfra password="REPLACE_WITH_A_RANDOM_PASSWORD"
/user ssh-keys import public-key-file=routeros-pyinfra.pub user=pyinfra
```

## Configure SSH aliases

Add each block to `~/.ssh/config` on the machine that holds the corresponding
private key.

```sshconfig
Host rtr-core-01-admin
    HostName 192.168.88.1
    User admin
    IdentityFile ~/.ssh/routeros-admin
    IdentitiesOnly yes
    PreferredAuthentications publickey

Host rtr-core-01-pyinfra
    HostName 192.168.88.1
    User pyinfra
    IdentityFile ~/.ssh/routeros-pyinfra
    IdentitiesOnly yes
    PreferredAuthentications publickey
```

## Test both logins

From a new terminal, run each command on the machine with the matching key. Both
should print router details without asking for a RouterOS password.

```sh
ssh rtr-core-01-admin '/system/resource/print'
ssh rtr-core-01-pyinfra '/system/resource/print'
```

After both tests pass, you can disable SSH password login for **all users with
imported keys**. Run this in the original RouterOS session:

```routeros
/ip ssh set always-allow-password-login=no
```

Users without keys can still log in with a password.

**Using pyinfra:** RouterOS provides its own CLI, not a Unix shell. Target
`@local` in pyinfra and run SSH commands from the runner.
