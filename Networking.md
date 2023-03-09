**sd-network** enables network connectivity during the [initramfs phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the Linux boot process. This is achieved by starting the systemd network manager `systemd-networkd`. The install hook `sd-network` takes care of providing the initramfs image with all required binaries, network drivers, configuration files and enabling the systemd service `systemd-networkd`.

# Configuration

Add `sd-network` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must be positioned somewhere after (right of) `autodetect` and after `systemd`. Apart from that the concrete position is irrelevant.

By default the configuration of `systemd-networkd` is copied verbatim into the initramfs image, i.e. the directory `/etc/systemd/network` and everything below. Usually this setup is desired.

Under certain circumstances it may be necessary that the configuration of `systemd-networkd` during the initramfs phase must deviate from the configuration during normal operation. In these cases you can specify the directory where to copy the configuration from by setting the variable `SD_NETWORK_CONFIG` somewhere in `/etc/mkinitcpio.conf`.

E.g. you may want to avoid that a wireguard tunnel is established during the initramfs phase. (The tunnel is of no use in this early phase of your system and the configuration files contain sensitive information that could by easily extracted from the initramfs image.)  So make a deep copy of `/etc/systemd/network` in `/etc/systemd/network-initramfs` and strip everything that is relevant for the wireguard tunnel (probably `wg0.netdev` and `wg0.network`). Set

```bash
SD_NETWORK_CONFIG=/etc/systemd/network-initramfs
```

in `/etc/mkinitcpio.conf`.

Another use case for `SD_NETWORK_CONFIG` may be that network interfaces have different names during initramfs phase compared to the regular system.
