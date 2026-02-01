**sd-tinyssh** enables SSH access during the [initramfs
phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the
Linux boot process by means of [TinySSH](https://tinyssh.org/) (a minimalistic
SSH server). The install hook `sd-tinyssh` takes care of providing the
initramfs image with all binaries and configuration files required by TinySSH
and enabling the systemd socket unit `tinyssh@22.socket`. As a consequence
during initramfs phase systemd opens TCP port 22. Every incoming connection
request triggers a separate TinySSH process that handles one SSH session. (The
port is configurable as of version 0.5. See below.)

There are two vital prerequisites that must be met:

* [sd-network](Networking) from package *mkinitcpio-systemd-extras* must also
  be activated and configured in `/etc/mkinitcpio.conf`.

* Package *tinyssh* must have been installed so that TinySSH's binaries can be
  copied into the initramfs.

It has to be mentioned that TinySSH is a minimal SSH server. It therefore lacks
several features that you may know from OpenSSH. See the
[FAQ](https://tinyssh.org/faq.html) on TinySSH's web site. Notably TinySSH only
supports keys of type of type ED25519.

Like every SSH server TinySSH in the initramfs must be able to present a server
key (aka host key). This server key is either

* copied from `$SD_TINYSSH_KEYDIR` if this directory exists and contains the
  public key (`ed25519.pk`) and the secret key (`.ed25519.sk`). Or

* copied from `/etc/tinyssh/sshkeydir/` if this directory exists and
  contains the public key (`ed25519.pk`) and the secret key (`.ed25519.sk`). Or

* converted on-the-fly from the OpenSSH key `/etc/ssh/ssh_host_ed25519_key`.
  This requires that *python* has also been installed (which is the case with
  most systems).

The last two options do not apply when `SD_TINYSSH_KEYDIR` has been set. If
this logic produces no server key the install hook `sd-tinyssh` aborts with an
error.

The hook also copies all ED25519 public keys of *root* (from
`/root/.ssh/authorized_keys`) to the initramfs image (and ensures that at least
one ED25519 public key exists). This allows to log in with ssh as *root*. (The
source keys file is configurable as of version 0.5. See below.)

The hook `sd-tinyssh` enlarges the initramfs image by approximately 110KiB,
that's around 62KiB for the zstd compressed archive.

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

`sd-tinyssh` produces a warning as long as variable `SD_TINYSSH_KEYDIR` has not
been set.

> Reusing the host keys from the regular operating environment poses a security risk.
> See https://github.com/wolegis/mkinitcpio-systemd-extras/wiki/TinySSH-server for details.

It is trivially easy to extract the server key from the initramfs image located
on the unencrypted boot partition. This may allow a *man in the middle* to
impersonate your server and thus intercept the traffic between you and your SSH
server. The attack will go unnoticed since from the client's perspective the
server key was as expected.

Unfortunately, there is no way to remedy this risk completely as a server key
is required - also for TinySSH in the initramfs. The best you can do is to use
a different server key for your initramfs image. This way at least the server
key of your regular operating environment cannot leak.

Use configuration variable `SD_TINYSSH_KEYDIR` to point `sd-tinyssh` to the
location of a separate pair of keys (`ed25519.pk` and `.ed25519.sk`) to be
copied into your initramfs. This will also silence the above mentioned warning.

As nearly always in IT this added security comes with a loss in usability.
Depending on whether you connect to your server during initramfs phase (e.g. to
unlock your encrypted root partition) or during regular operation the server
will present different server keys - and your SSH client will complain.

One possible solution to deal with that is to configure separate `Host`
sections in your `$HOME/.ssh/config`, e.g.:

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

This way you have to use `ssh myserver-init` to connect to TinySSH during
initramfs phase and `ssh myserver` to connect to the same machine while running
in regular operating environment.

# Configuration

Add `sd-tinyssh` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must
be positioned somewhere after (right of) `systemd`.  Apart from that the
concrete position is irrelevant.

There are five configuration variables affecting the behavior of the install
hook or the TinySSH server. These can be specified somewhere in
`/etc/mkinitcpio.conf` (or in some file in `/etc/mkinitcpio.conf.d`):

*   **`SD_TINYSSH_COMMAND`**: With the hook `sd-tinyssh` you can log into the
    Linux system during the initramfs phase as *root*. By default you get a
    shell (busybox dash) and can perform interactive tasks. This variable
    defines a shell command that is used as argument of `sh -c` (i.e. it may
    contain blanks, double quotes and all kinds of special characters that are
    interpreted by the shell (See note below!)). The resulting command is
    executed instead of `sh` after login. Set this variable somewhere in
    `/etc/mkinitcpio.conf`. The SSH session terminates as soon as this command
    terminates.

    A good usage example is to set

    ```bash
    SD_TINYSSH_COMMAND="systemd-tty-ask-password-agent --query --watch"
    ```

    This allows to unlock LUKS encrypted devices - but nothing more.

    > [!NOTE]
    > Due to the way how the command specified by `SD_TINYSSH_COMMAND` is
    > passed to the tinyssh executable usage of single quotes is highly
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
    >     cpio --extract --to-stdout etc/systemd/system/tinyssh@.service.d/override.conf
    > ```

*   **`SD_TINYSSH_SCRIPT`**: This variable is somewhat similar to
    `SD_TINYSSH_COMMAND`. It defines the name of a file containing a shell
    script (a sequence of shell commands). This script is executed after login
    and before the user gets to the interactive shell. Set this variable
    somewhere in `/etc/mkinitcpio.conf`.

    For example the script file specified by `SD_TINYSSH_SCRIPT` may contain
    `systemd-tty-ask-password-agent --query --watch`. This allows to unlock
    LUKS encrypted devices (similar to the above example with
    `SD_TINYSSH_COMMAND`), but with `Ctrl-C` the user can escape to an
    interactive shell.

    `SD_TINYSSH_COMMAND` takes precedence over `SD_TINYSSH_SCRIPT`.

*   **`SD_TINYSSH_PORT`**: With this configuration variable it is possible to
    change the port opened for TinySSH. Default is 22.

    This may be used to circumvent simple firewall rules, e.g. by using port
    443 instead of 22.

*   **`SD_TINYSSH_KEYDIR`**: Specifies a directory with server keys in
    TinySSH's native format (i.e.  `ed25519.pk` and `.ed25519.sk`) to be copied
    into initramfs instead of `/etc/tinyssh/sshkeydir/ed25519.pk` and
    `/etc/tinyssh/sshkeydir/.ed25519.sk` or `/etc/ssh/ssh_host_ed25519_key`.
    The intention is to use a different server key for the initramfs phase for
    security reasons. See above section [Server keys and security
    considerations](#server-keys-and-security-considerations) for details.

*   **`SD_TINYSSH_AUTHORIZED_KEYS`**: Set this configuration variable to
    specify some other source of the keys file `authorized_keys` used for
    *root* in the initramfs.
