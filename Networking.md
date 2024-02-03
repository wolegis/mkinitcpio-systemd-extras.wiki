**sd-network** enables network connectivity during the [initramfs phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs) of the Linux boot process. This is achieved by starting the systemd network manager `systemd-networkd`. The install hook `sd-network` takes care of providing the initramfs image with all binaries, network drivers, configuration files required by `systemd-networkd` and enabling the systemd service `systemd-networkd.service`.

# Configuration

Add `sd-network` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must be positioned somewhere after (right of) `autodetect` and after `systemd`. Apart from that the concrete position is irrelevant.

By default the configuration of `systemd-networkd` is copied unaltered into the initramfs image, i.e. the directory `/etc/systemd/network` and everything below. Usually this setup is desired. But see *Predictable Network Interface Names* below.

Under certain circumstances it may be necessary to use some other configuration of `systemd-networkd` during the initramfs phase compared to the configuration during normal operation. There are two additional settings to alter the `systemd-networkd` configuration for the initramfs phase:

*   **`SD_NETWORK_EXCLUDES`**: This is a bash array to specify filenames and [globs](https://man7.org/linux/man-pages/man7/glob.7.html) (e.g. `"wg*"`) that will be excludes when copying configuration files in and below `/etc/systemd/network` to the initramfs image.

    E.g. you may want to avoid that a wireguard tunnel is established during the initramfs phase. (The tunnel is of no use in this early phase of your system and the configuration files contain sensitive information that could be easily extracted from the initramfs image.) So specify `SD_NETWORK_EXCLUDES` somewhere in `/etc/mkinitcpio.conf`:

    ```bash
    SD_NETWORK_EXCLUDES=("wg*")
    ```

    This assumes that the configuration of the wireguard tunnel has been stored in files with names beginning with `wg`. `SD_NETWORK_EXCLUDES` is a bash array so the parentheses are required. Entries have to be separated by blanks. Put all globs in quotes to prevent them from being expanded too early. Otherwise you may experience undesired behavior.

*   **`SD_NETWORK_CONFIG`**: With this setting in your `/etc/mkinitcpio.conf` you can specify an alternative source directory where the configuration for `systemd-networkd` is copied from, e.g.:

    ```bash
    SD_NETWORK_CONFIG=/etc/systemd/network-initramfs
    ```

    Mind that using `SD_NETWORK_CONFIG` poses a risk that you must be aware of: Usually the configuration in `$SD_NETWORK_CONFIG` is in some way derived from the configuration in `/etc/systemd/network`. When later something has to be changed in `/etc/systemd/network` you may forget about applying this change also to the configuration in `$SD_NETWORK_CONFIG`. This may (or may not) render your system inaccessible after the next reboot!

Both options can be combined (although this rarely makes sense).

# Predictable Network Interface Names

An important detail to keep in mind is the topic of [predictable network interface names](https://systemd.io/PREDICTABLE_INTERFACE_NAMES/). In short, systemd (with the help of udev) takes care of naming all network interfaces in a consistent (predictable) way, overriding names assigned by the kernel (e.g. `eth0`, `eth1`, etc.). The latter names are assigned in a non-predictable way, i.e. a certain network interface may be assigned `eth0` at one instance, while after the next reboot the very same network interface may be named `eth2`.

Unfortunately, by default this *predictable network interface names* stuff is not present during initramfs phase. In other words, during early boot network interface names follow the non-predictable naming scheme with `eth0`, `eth1`, `wlan0`, `wlan1`, etc., while with the final operating environment you will encounter network interface names like `enp2s0`, `wlp0s20f3`, etc.

This has the unpleasant consequence, that in many cases network configuration files in and below `/etc/systemd/network` that are used by `systemd-networkd` for the final operating environment will not work during initramfs phase. There are several approaches how to deal with this complication. The following two are recommended:

*   **Avoid network interface names all together**: Instead of identifying your network interfaces by their name (being unreliable during initramfs phase) you can use their MAC address or their persistent path. For example:

    ```
    [Match]
    MACAddress=00:1C:06:30:9F:15
    ```

    or

    ```
    [Match]
    Path=platform-xhci-hcd.5.auto-usb-0:1:1.0
    ```

    The latter can be determined with

    ```
    udevadm info --query=property --property=ID_PATH sys-subsystem-net-devices-<nic-name>.device
    ```

    where `<nic-name>` is the network interface name as reported by `ip link`.

*   **Bring predictable network interface names to initramfs**: It is fairly easy to make predictable network interface names available during initramfs phase. Just add

    ```
    /usr/lib/udev/rules.d/75-net-description.rules
    /usr/lib/udev/rules.d/80-net-setup-link.rules
    /usr/lib/systemd/network/99-default.link
    ```

    to the array `FILES` in `/etc/mkinitcpio.conf`. This way you get the very same network interface names during initramfs phase as in your final operating environment.

With both above approaches you can use the configuration files for `systemd-networkd` in your final operating environment unaltered also for the initramfs phase, i.e. no need for variable `SD_NETWORK_CONFIG` in `/etc/mkinitcpio.conf`.
