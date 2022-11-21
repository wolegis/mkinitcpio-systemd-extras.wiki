**sd-resolve** enables name resolution (typically via DNS) during the [initramfs phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the Linux boot process. This is achieved by starting the systemd name resolver `systemd-resolved`. The install hook `sd-resolve` takes care of providing the initramfs image with all required binaries and configuration files and enabling the systemd service `systemd-resolved`.

# Configuration

Add `sd-resolve` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must be positioned somewhere after (right of) `autodetect` and after `systemd`. Apart from that the concrete position is irrelevant.

By default the configuration of `systemd-resolved` is copied verbatim into the initramfs image, i.e. the file `/etc/systemd/resolved.conf` and the directory `/etc/systemd/resolved.conf.d` and everything below.

In certain cases you may need a configuration of `systemd-resolved` during initramfs phase that differs from the configuration during normal operation. Set the variable `SD_RESOLVE_CONFIG` in `/etc/mkinitcpio.conf`. This variable specifies an alternative configuration file that is copied to `/etc/systemd/resolved.conf` in the initramfs image. If the directory `${SD_RESOLVE_CONFIG}.d` exists it is also copied into the initramfs image to `/etc/systemd/resolved.conf.d`.

Imagine you run your own local recursive DNS resolver during normal operation, like e.g. *unbound*. Usually this means that `systemd-resolved` must not be enabled. So its configuration files are not used, i.e. probably are just the default or absent at all. The local recursive DNS resolver will most likely not run during initramfs phase as being too heavy for the limited initramfs image. To get (non-recursive) DNS resolution during initramfs phase use the install hook `sd-resolve` as described above. Additionally put the configuration in (e.g.) `/etc/systemd/resolved-initramfs.conf` and optionally in files under `/etc/systemd/resolved-initramfs.conf.d`. Finally set

```bash
SD_RESOLVE_CONFIG=/etc/systemd/resolve-initramfs.conf
```

in `/etc/mkinitcpio.conf`.
