**sd-dropbear** enables SSH access during the [initramfs
phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the
Linux boot process by means of
[Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) (a relatively small
SSH server). The install hook `sd-dropbear` takes care of providing the
initramfs image with all binaries and configuration files required by dropbear
and enabling the listening TCP port 22 (or some other). Every incoming
connection request triggers a separate dropbear process that handles one SSH
session.

There are two vital prerequisites that must be met:

* [sd-network](Networking) from package *mkinitcpio-systemd-extras* must also
  be activated and configured in `/etc/mkinitcpio.conf`.

* Package *dropbear* must have been installed so that Dropbear's binaries can
  be copied into the initramfs.

Like every SSH server also Dropbear in the initramfs must be able to present a
server key (aka host key). Dropbear supports several key algorithms, the
corresponding key files are `dropbear_ed25519_host_key`,
`dropbear_rsa_host_key`, `dropbear_ecdsa_host_key` and `dropbear_dss_host_key`.
These files are copied from `$SD_DROPBEAR_KEYDIR` (default `/etc/dropbear`).

It is highly recommended to provide the server key files in encrypted form
(with an `.enc` suffix), created with `systemd-creds`. (See section
[Server keys and security considerations](#user-content-server-keys-and-security-considerations)
below for details.)

In case `$SD_DROPBEAR_KEYDIR` (or `/etc/dropbear`) does not exist or does not
contain server key files (either plaintext or encrypted) the hook `sd-dropbear`
tries to convert the corresponding OpenSSH server keys
`/etc/ssh/ssh_host_{keytype}_key` on-the-fly.  In this case you will see a
warning about possible security risks (see below).

Mind that encrypted Dropbear server keys, plaintext Dropbear server keys and
converted OpenSSH server keys will not be mixed. Only one of those categories
will be copied into the initramfs image.

If none of the above options produces at least one valid server key the install
hook `sd-dropbear` aborts with an error.

The hook `sd-dropbear` also copies all public keys of *root* (from
`$SD_DROPBEAR_AUTHORIZED_KEYS`, default `/root/.ssh/authorized_keys`) to the
initramfs image. This allows to log in with ssh as *root*. Many (but not all)
options of OpenSSH that can be specified in this file on a per-key basis are
also respected by Dropbear. See the Dropbear
[man page](https://man.archlinux.org/man/dropbear.8) for all details. See
[Configuration](#user-content-configuration) below how a customized
`authorized_keys` file can be copied into the initramfs image.

Password based login is disabled intentionally, i.e. you have to use a pair of
private and public keys to authenticate.

The hook `sd-dropbear` enlarges the initramfs image by approximately 340KiB,
that's around 185KiB for the zstd compressed archive.

> [!CAUTION]
> Probably the most common use case for this hook is to remotely unlock an
> encrypted partition (or device) before it can be mounted by systemd. Mind
> that by default systemd only waits 90 seconds for the unlocked partition (or
> device). After that systemd will give up and enter some emergency mode. You
> are then effectively locked out! To avoid this painful situation define the
> kernel parameter `rootflags=x-systemd.device-timeout=0` in the configuration
> of your boot loader. With this setting systemd will wait forever. See
> [systemd.mount](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html#x-systemd.device-timeout=)
> for details.

# Server keys and security considerations

`sd-dropbear` produces a warning when the server keys have been converted
on-the-fly from the corresponding OpenSSH server keys:

> Reusing the host keys from the regular operating environment poses a security risk.
> See https://github.com/wolegis/mkinitcpio-systemd-extras/wiki/Dropbear-SSH-server for details.

This warning is issued under the assumption that you use OpenSSH for the
regular operating environment. Effectively, with the conversion copies of your
OpenSSH server keys have been copied to the initramfs image.  It is trivially
easy to extract the server keys from the initramfs image located on the
unencrypted boot partition. This may allow a *man in the middle* to impersonate
your server and thus intercept the traffic between you and your SSH server. The
attack will go unnoticed since from the client's perspective the server key was
as expected.

The best you can do is to use encrypted Dropbear server keys. The second best
option is to use a completely separate set of server keys (not derived from the
'regular' server keys ).

> [!NOTE]
> The following options and commands assume that you keep your Dropbear server
> keys in `/etc/dropbear`. It is perfectly fine to use some other directory.
> But when you do so you have to specify this directory with
> `SD_DROPBEAR_KEYDIR` in `mkinitcpio.conf`.

## Using encrypted server keys

The basic idea of this option is to store the server keys in encrypted form in
the initramfs image. systemd will decrypt these keys only when a new SSH
session is initiated and provide it to the `dropbear` process on an ephemeral
filesystem. Thus the plaintext server keys will never touch persistent storage.

> [!IMPORTANT]
> This option requires that a TPM2 compliant module is present in your system
> to encrypt and later decrypt the server keys. Nowadays, this is almost always
> true for Intel or AMD based desktop systems and also for many dedicated
> servers.  However, this is not true for many virtual servers and ARM based
> systems.

`sd-dropbear` expects the encrypted server keys as
`dropbear_{keytype}_host_key.enc` in `/etc/dropbear`. When at least one of
these files is present they are copied into the initramfs image instead of the
plaintext server key files and the systemd server unit for `dropbear` is set up
in a way that the encrypted server keys are decrypted on-the-fly during startup
of each dropbear service.  (See
[Credentials](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#Credentials)
in systemd's documentation for details.)

### Preparations

1.  Check if your system has a TPM2 chip:

    ```
    systemd-analyze has-tpm2
    ```

    The tool needs to report *yes*. Otherwise encrypting and decrypting the
    server keys will not work.

2.  Get hold of some Dropbear server keys, either by converting your
    OpenSSH server keys:

    ```
    dropbearconvert openssh dropbear \
        /etc/ssh/ssh_host_{keytype}_key /etc/dropbear/dropbear_{keytype}_host_key
    ```

    or by creating a separate set of server
    keys<sup>[[1]](#user-content-footnote-1)</sup>:

    ```
    dropbearkey -t {keytype} -f /etc/dropbear/dropbear_{keytype}_host_key
    ```

    The latter option comes with the complication that your system will present
    different server keys depending on whether you are connecting to Dropbear
    during the initramfs phase or to the SSH server in the regular operating
    environment. (See [Using a separate set of server
    keys](#using-a-separate-set-of-server-keys) below how to deal with that.)

3.  Encrypt the server keys:

    ```
    systemd-creds encrypt --with-key=tpm2 --name=dropbear_{keytype}_host_key \
        /etc/dropbear/dropbear_{keytype}_host_key \
        /etc/dropbear/dropbear_{keytype}_host_key.enc
    ```

    This encrypts the Dropbear server keys with a key hidden in the TPM. The
    keys are thus bound to this very system. In other words: Always encrypt and
    decrypt on the same system!

    As desired, you will end up with encrypted keys in your initramfs image.
    However, anyone who can boot ANY operating system on the machine (e.g. from
    a USB stick) will be able to decrypt the server keys. It is therefore
    recommended to additionally bind against at least PCR0 (firmware) and PCR7
    (secure boot state):

    ```
    systemd-creds encrypt --with-key=tpm2 --tpm2-pcrs=0+7 --name=dropbear_{keytype}_host_key \
        /etc/dropbear/dropbear_{keytype}_host_key \
        /etc/dropbear/dropbear_{keytype}_host_key.enc
    ```

    Mind that after a firmware update or a secure boot policy change the
    keys must be encrypted again.

4.  (Optional) Make backups of the plaintext keys and delete them. This step is
    less important when `/etc/dropbear` is on an encrypted filesystem.

5.  Recreate your initramfs image with

    ```
    mkinitcpio -P
    ```

    The hook `sd-dropbear` will recognize the encrypted servers key by their
    names `dropbear_{keytype}_host_key.enc` and setup everything so that these
    encrypted keys will be used.

## Using a separate set of server keys

In case you cannot use the above option with encrypted server keys, the second
best option is to use a different set of server keys for your initramfs image.
This way at least the server keys of your regular operating environment cannot
leak.

Create the separate keys with <sup>[[1]](#user-content-footnote-1)</sup>:

```
dropbearkey -t {keytype} -f /etc/dropbear/dropbear_{keytype}_host_key
```

As nearly always in IT the added security comes with a loss in usability.
Depending on whether you connect to your server during initramfs phase (e.g. to
unlock your encrypted root partition) or during regular operation the server
will present different server keys - and your SSH client will complain.

One possible solution to deal with that is to configure separate `Host`
sections in `$HOME/.ssh/config` on the client side, e.g.:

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

## Silencing the security warning

There may be situations where you have good reasons not to go with any of the
two options mentioned above. To at least silence the security warning you just
have to avoid the on-the-fly conversion of your OpenSSH server keys. Do the
conversion yourself:

```
dropbearconvert openssh dropbear \
    /etc/ssh/ssh_host_{keytype}_key /etc/dropbear/dropbear_{keytype}_host_key
```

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

    By setting the variable `SD_DROPBEAR_AUTHORIZED_KEYS` in
    `/etc/mkinitcpio.conf` you can specify an alternative version of
    `authorized_keys` to be copied into the initramfs image and later to be
    used by Dropbear.

    See the [Dropbear man page](https://man.archlinux.org/man/dropbear.8#FILES)
    for possible options regarding `authorized_keys`.

    For example you may want to limit *root* to unlocking LUKS encrypted
    devices after having logged into the initramfs environment (instead of `sh`
    or any command provided by the SSH client). To achieve this make a copy of
    root's `authorized_keys` and put `command="..."` in front of the entry used
    for authentication, i.e.:

    ```
    command="systemd-tty-ask-password-agent --query" ssh-ed25519 AAAAC3Nza...
    ```

    Then specify `SD_DROPBEAR_AUTHORIZED_KEYS` somewhere in
    `/etc/mkinitcpio.conf` naming the modified copy.

*   **`SD_DROPBEAR_COMMAND`**: This is an even stricter option to override the
    command to be executed after login. It applies to all users and all keys
    (and overrules any `command="..."` given for any key or any command
    provided by the SSH client). This variable defines a shell command that is
    used as argument of `sh -c` (i.e. it may contain blanks, double quotes and
    all kinds of special characters that are interpreted by the shell, see note
    below). The resulting command is executed instead of `sh` after login.  Set
    this variable somewhere in `/etc/mkinitcpio.conf`. The SSH session
    terminates as soon as this command terminates.

    A good usage example is to set

    ```bash
    SD_DROPBEAR_COMMAND="systemd-tty-ask-password-agent --query"
    ```

    This allows to unlock LUKS encrypted devices with no option to escape to an
    interactive shell.

> [!NOTE]
> Due to the way how the command specified by `SD_DROPBEAR_COMMAND` is passed
> to the dropbear executable usage of single quotes is highly problematic. It's
> best to avoid single quotes all together - unless you know exactly what you
> are doing. Refer to systemd's documentation regarding [command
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
    Dropbear's native format (`dropbear_{ed25519,rsa,ecdsa,dss}_host_key` or
    `dropbear_{ed25519,rsa,ecdsa,dss}_host_key.enc` for the encrypted form) to
    be copied into the initramfs image. Default is `/etc/dropbear`.

*   **`SD_DROPBEAR_PORT`**: With this configuration variable it is possible to
    change the port opened for Dropbear. Default is 22.

    This may be used to circumvent simple firewall rules, e.g. by using port
    443 instead of 22.

----

<a name="footnote-1">[1]</a> Creating just one type of server key is usually sufficient as long as you 
know that all clients can deal with this type.

