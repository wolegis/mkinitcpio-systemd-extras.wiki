**sd-hold** delays reaching systemd target *sysinit* (and thus also delays the following boot process). This can be used to perform all kinds of actions during the [initramfs phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the Linux boot process. This is achieved by spinning up a forking 'service' that creates the file `/etc/hold` and then waits until this file has been deleted by some other means. The service then terminates and is regarded as *active* by systemd. Since the activation of the mkinitcpio hook *sd-hold* includes a *required-by* relation between the hold service and sysinit.target the latter can only be reached when the hold service becomes *active*, i.e. has terminated.

Mind that some access to the preliminary linux system during the initramfs phase is required. Otherwise you will not be able to delete `/etc/hold` and the boot process will be delayed forever. Options are

 * Include [TinySSH server](TinySSH-server) into your initramfs image (together with [networking](Networking)).

 * Enable console access. (To be evaluated.)

# Configuration

Add `sd-hold` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must be positioned somewhere after (right of) `systemd`. Apart from that the concrete position is irrelevant. No further configuration is required.
