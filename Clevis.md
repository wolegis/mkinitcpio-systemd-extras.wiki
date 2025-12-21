**sd-clevis** enables automatic unlocking of LUKS encrypted volumes during the
[initramfs phase](https://wiki.archlinux.org/title/Arch_boot_process#initramfs)
of the Linux boot process by means of
[Clevis](https://github.com/latchset/clevis).  It is prepared to perform key
retrieval either with the help of
[TPM2](https://wiki.archlinux.org/title/Trusted_Platform_Module) or with the
help of one or more [Tang](https://github.com/latchset/tang) server(s).  By
means of [Shamir Secret Sharing
(SSS)](https://github.com/latchset/clevis#pin-shamir-secret-sharing) it is also
possible to combine TPM2 and Tang.  The install hook *sd-clevis* takes care of
providing the initramfs image with all binaries and scripts required by Clevis
to decrypt LUKS volumes. (But see *Prerequisistes* below.)

The LUKS encrypted volumes of your system need to be prepared with (and for)
Clevis ([binding](https://wiki.archlinux.org/title/Clevis#Bind_a_LUKS_volume)
in Clevis lingo). An additional encrypted key is stored in one of the key slots
of the LUKS header together with vital information about how to decrypt the
key.  This includes whether to use TPM2 or Tang. In the case of Tang this also
includes the URL(s) of the Tang server(s) to use for key retrieval. More
parameters are possible or even necessary (e.g. when Secure Boot comes into
play).

During the initramfs phase of your system's boot process Clevis determines what
key slots contain configuration and key material created by a previous Clevis
binding. It applies the corresponding key retrieval method (TPM2 or Tang),
decrypts the LUKS master key stored in the key slot and finally unlocks the
LUKS volume. All without user intervention and without additional
configuration.

# Prerequisites

* Of course, package
  [clevis](https://archlinux.org/packages/extra/x86_64/clevis/) must
  have been installed, so that *sd-clevis* is able to find and copy all
  required binaries and scripts. *sd-clevis* aborts with an error when the
  package is not present.

* In **all cases** *sd-clevis* requires that the install hook *sd-encrypt* has
  also been configured in `/etc/mkinitcpio.conf`.

* For key retrieval with **TPM2** the package
  [tpm2-tools](https://archlinux.org/packages/extra/x86_64/tpm2-tools/) also
  needs to be installed. *sd-clevis* issues a warning when it is not present
  indicating that key retrieval with TPM2 will not work.

* For key retrieval with **Tang**

  * the package [curl](https://archlinux.org/packages/core/x86_64/curl/) is
    required. *sd-clevis* will issue a warning when it is not present
    indicating that key retrieval with Tang will not work.

  * the install-hook [sd-network](../Networking) (and probably also
    [sd-resolve](../Name-Resolution)) must have been configured in
    `/etc/mkinitcpio.conf`.

  * at least one Tang server must be reachable from your system.

If neither *curl* nor *tpm2-tools* has been installed *sd-clevis* aborts with
an error message.

# Configuration

Add `sd-clevis` to the array `HOOKS` in `/etc/mkinitcpio.conf`. The entry must
be positioned somewhere after (right of) `autodetect` and after `systemd`.
Apart from that the concrete position is irrelevant.

There is no additional configuration required for using *sd-clevis*. All
necessary information is specified during binding and stored in some key slot
together with the encrypted key.

# Binding (Volume Preparation)

To prepare an (already existing) LUKS encrypted volume for unlocking with TPM2
you may apply

```
# clevis luks bind -d <device> tpm2 '{}'
```

`'{}'` are the parameters  - none.

For Tang you may apply

```
# clevis luks bind -d <device> tang '{"url":"<tang-server-url>"}'
```

Links:

[Arch Linux Wiki article](https://wiki.archlinux.org/title/Clevis#Bind_a_LUKS_volume)

[Man page clevis-luks-bind](https://man.archlinux.org/man/extra/clevis/clevis-luks-bind.1.en)

[Clevis documentation](https://github.com/latchset/clevis#binding-luks-volumes)
