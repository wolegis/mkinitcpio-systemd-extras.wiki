**sd-retarder** extends the initramfs phase of the Linux boot process to a
configurable amount of time (default 20s). In case a SSH connection is
established during this time (enabled by other install hooks like
[sd-tinyssh](TinySSH-server) and [sd-network](Networking)) the initramfs phase
is extended even longer until the last SSH connection has been terminated.

This way *sd-retarder* allows to access the preliminary Linux system during
iniramfs phase (while still being able to completely boot up to the final
operating environment without user intervention). This can be used to perform
all kinds of actions that require filesystems not being mounted yet, e.g.
backup, restore, merging of snapshots, etc.

> [!NOTE]
> *sd-retarder* is NOT required if the purpose of a SSH connection during
> initramfs phase is to unlock one or more LUKS encrypted volume(s) that are
> used by the final operating environment. In this case systemd waits anyway
> until those volumes become available (i.e. have been unlocked).

# Configuration

Add `sd-retarder` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry
must be positioned somewhere after (right of) `systemd`. Apart from that the
concrete position is irrelevant.

There are two additional configuration parameters that can be specified
somewhere in `/etc/mkinitcpio.conf`:

*   **`SD_RETARD_SECONDS`**: Number of seconds systemd remains in the initramfs
    phase. (Default 20)

*   **`SD_RETARD_SSH_SERVICE`**: The name of the SSH service that should be
    checked for active SSH connections. Either `tinyssh` (default) or
    `dropbear`. Other values are tolerated, but keep in mind that the retarder
    checks for services spawned by means of a corresponding socket unit, i.e.
    services of the form `$SD_RETARD_SSH_SERVICE@*.service`. If this sounds
    like gobbledegook for you, you better stick with `tinyssh` or `dropbear`.
