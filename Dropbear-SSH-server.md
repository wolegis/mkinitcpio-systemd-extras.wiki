**sd-dropbear** enables SSH access during the [initramfs
phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the
Linux boot process by means of
[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) (a relatively small
SSH server). The install hook `sd-dropbear` takes care of providing the
initramfs image with all  binaries and configuration files required by dropbear
and enabling the systemd socket unit `dropbear@22.socket`. As a consequence
during initramfs phase systemd opens TCP port 22. Every incoming connection
request triggers a separate dropbear process that handles one SSH session. (The
port is configurable as of version 0.5. See below.)

There are two vital prerequisites that must be met:

* [sd-network](Networking) from package *mkinitcpio-systemd-extras* must also
  be activated and configured in `/etc/mkinitcpio.conf`.

* Package *dropbear* must have been installed so that Dropbear's binaries can
  be copied into the initramfs.

Like every SSH server Dropbear in the initramfs must be able to present a
server key. The server keys are either

* copied from `$SD_DROPBEAR_KEYDIR` if this directory exists and contains at
  least one of the files `dropbear_dss_host_key`, `dropbear_rsa_host_key`,
  `dropbear_ecdsa_host_key`, `dropbear_ed25519_host_key`. Or 

* copied from `/etc/dropbear` looking for the same files as mentioned above. Or

* converted on-the-fly from the OpenSSH host keys `/etc/ssh/ssh_host_rsa_key`,
  `/etc/ssh/ssh_host_ecdsa_key`, `/etc/ssh/ssh_host_ed25519_key`.

The last two options do not apply when `SD_DROPBEAR_KEYDIR` has been set.  If
none of these options yields at least one server key the install hook
`sd-dropbear` aborts with an error. Also mind that native Dropbear host keys
and converted OpenSSH host keys will not be mixed.

The hook also copies all public keys of *root* (i.e.
`/root/.ssh/authorized_keys`) to the initramfs image. This allows to log in
with ssh as *root*. Many (but not all) options of OpenSSH that can be specified
in this file on a per-key basis are also respected by Dropbear. See the [man
page](https://man.archlinux.org/man/dropbear.8) for all details. See
Configuration below how a customized `authorized_keys` file can be copied into
the initramfs image.

Password based login is disabled intentionally, i.e. you have to use a pair of
private and public keys to authenticate.

The hook `sd-dropbear` enlarges the initramfs image by approximately 340KiB,
that's around 185KiB for the zstd compressed archive.

> [!CAUTION]
> Probably the most common use  case for this hook is to remotely unlock an
> encrypted partition (or device) before it can be mounted by systemd. Mind
> that by default systemd only waits 90 seconds for the unlocked partition (or
> device). After that systemd will give up and enter some emergency mode. You
> are then effectively locked out! To avoid this painful situation define the
> kernel parameter `rootflags=x-systemd.device-timeout=0` in the configuration
> of your boot loader. With this setting systemd will wait forever. See
> [systemd.mount](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html#x-systemd.device-timeout=)
> for details.

# Server keys and security considerations

`sd-dropbear` produces a warning as long as variable `SD_DROPBEAR_KEYDIR` has
not been set.

> Reusing the host keys from the regular operating environment poses a security risk.
> See https://github.com/wolegis/mkinitcpio-systemd-extras/wiki/Dropbear-SSH-server for details.

It is trivially easy to extract the server key from the initramfs image located
on the unencrypted boot partition. This may allow a *man in the middle* to
impersonate your server and thus intercept the traffic between you and your SSH
server. The attack will go unnoticed since from the client's perspective the
server key was as expected.

Unfortunately, there is no way to remedy this risk completely as a server key
is required - also for Dropbear in the initramfs. The best you can do is to use
a different server key for your initramfs image. This way at least the server
key of your regular operating environment cannot leak.

Use configuration variable `SD_DROPBEAR_KEYDIR` to point `sd-dropbear` to the
location of separate server key(s) to be copied into your initramfs. This will
also silence the above mentioned warning.

As nearly always in IT this added security comes with a loss in usability.
Depending on whether you connect to your server during initramfs phase (e.g. to
unlock your encrypted root partition) or during regular operation the server
will present different server keys - and your SSH client will complain.

One possible solution to deal with that is to configure separate `Host` sections in
your `$HOME/.ssh/config`, e.g.:

```
Host myserver
    Hostname myserver.mydoma.in
    IdentityFile ....
    IdentitiesOnly yes
    CheckHostIP yes
    User root

Host myserver-init
    Hostname myserver.mydoma.in
    IdentityFile ....
    IdentitiesOnly yes
    CheckHostIP no
    User root
    HostKeyAlias myserver-init
```

This way you have to use `ssh myserver-init` to connect to the Dropbear SSH
server during initramfs phase and `ssh myserver` to connect to the same machine
while running in regular operating environment.

# Configuration

Add `sd-dropbear` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry
must be positioned somewhere after (right of) `systemd`.  Apart from that the
concrete position is irrelevant.

There are four configuration variables affecting the behavior of the install
hook or the Dropbear SSH server. These can be specified somewhere in
`/etc/mkinitcpio.conf` (or in some file in `/etc/mkinitcpio.conf.d`):

*   **`SD_DROPBEAR_AUTHORIZED_KEYS`**: By default the hook `sd-dropbear` copies
    `/root/.ssh/authorized_keys` into the initramfs. This file contains all
    public keys that can be used (in conjunction with the corresponding private
    keys) to authenticate and login as *root*. There may be cases (see below)
    where a customized version of this file is required for initramfs.

    So by setting the variable `SD_DROPBEAR_AUTHORIZED_KEYS` in
    `/etc/mkinitcpio.conf` you can specify an alternative version of
    `authorized_keys` to be copied into the initramfs and later to be used by
    Dropbear.

    See the [Dropbear man page](https://man.archlinux.org/man/dropbear.8#FILES)
    for possible options regarding `authorized_keys`.

    For example you may want to limit *root* to unlocking LUKS encrypted
    devices (instead of `sh` or any command provided by the SSH client) after
    having logged into the initramfs environment. To achieve this make a copy
    of root's `authorized_keys` and put `command="..."` in front of the entry
    used for authentication, i.e.:

    ```
    command="systemd-tty-ask-password-agent" ssh-ed25519 AAAAC3Nza...
    ```

    Then specify `SD_DROPBEAR_AUTHORIZED_KEYS` somewhere in
    `/etc/mkinitcpio.conf` naming the modified copy.

*   **`SD_DROPBEAR_COMMAND`**: This is an even stricter option to override the
    command to be executed after login. It applies to all users and all keys
    (and overrules any `command="..."` given for any key or any command
    provided by the SSH client). This variable defines a shell command that is
    used as argument of `sh -c` (i.e. it may contain blanks, double quotes and
    all kinds of special characters that are interpreted by the shell (See note
    below!)). The resulting command is executed instead of `sh` after login.
    Set this variable somewhere in `/etc/mkinitcpio.conf`. The SSH session
    terminates as soon as this command terminates.

    A good usage example is to set

    ```bash
    SD_DROPBEAR_COMMAND="systemd-tty-ask-password-agent"
    ```

    This allows to unlock LUKS encrypted devices with no option to escape to an
    interactive shell.

    > [!NOTE]
    > Due to the way how the command specified by `SD_DROPBEAR_COMMAND` is
    > passed to the dropbear executable usage of single quotes is highly
    > problematic. It's best to avoid single quotes all together - unless you
    > know exactly what you are doing. Refer to systemd's documentation
    > regarding [command
    > line](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Command%20lines)
    > and
    > [quoting](https://www.freedesktop.org/software/systemd/man/systemd.syntax.html#Quoting)
    > for all the details. After having run `mkinitcpio` check the resulting
    > command with
    > 
    > ```bash
    > zstdcat /boot/initramfs-linux.img | \
    >     cpio --extract --to-stdout etc/systemd/system/dropbear@.service
    > ```

*   **`SD_DROPBEAR_KEYDIR`**: Specifies a directory with server keys in
    Dropbear's native format (`dropbear_{dss,rsa,ecdsa,ed25519}_host_key`) to
    be copied into initramfs instead of `/etc/dropbear`. The intention is to
    use a different server key for the initramfs phase for security reasons.
    See above section [Server keys and security
    considerations](#server-keys-and-security-considerations) for details.

*   **`SD_DROPBEAR_PORT`**: With this configuration variable it is possible to
    change the port opened for Dropbear. Default is 22.

    This may be used to circumvent simple firewall rules, e.g. by using port
    443 instead of 22.
