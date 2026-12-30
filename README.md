# grub2-fll-fromiso

Boot an aptosid ISO from a file on your disk, through the GRUB menu. No USB stick
needed.

```sh
sudo apt install grub2-fll-fromiso
sudo mkdir -p /srv/ISO
sudo cp aptosid-*.iso /srv/ISO/
sudo update-grub
```

Run `update-grub` again whenever you add or remove an ISO.

- Your installed system must boot with GRUB. The ISO may use any boot loader.
- Plain partitions, btrfs and LVM all work.
- Leave the ISO in place while the live system runs, unless you boot with `toram`.
- Changes are not saved. For that, use a USB stick with persist.

## Settings

In `/etc/default/grub2-fll-fromiso`. Run `update-grub` afterwards.

| Setting | Meaning | Default |
|---|---|---|
| `FLL_GRUB2_ISO_LOCATION` | directories to search | `/srv/ISO` |
| `FLL_GRUB2_ISO_PREFIX` | how ISO names start | `aptosid fullstory` |
| `FLL_GRUB2_LANG` | language, e.g. `de_DE` | the ISO's |
| `FLL_GRUB2_TZ` | time zone, e.g. `Europe/Berlin` | the ISO's |
| `FLL_GRUB2_CHEATCODE` | extra [boot parameters](https://github.com/fullstory/fll-live-boot#boot-parameters-cheatcodes), e.g. `toram` | none |
| `FLL_GRUB2_SUBMENU` | `true`: one submenu per ISO | `false` |

## Other ISOs

| Package | For |
|---|---|
| `grub2-fedora-fromiso` | Fedora |
| `grub2-suse-fromiso` | openSUSE |
| `grub2-loopback-fromiso` | any ISO with a `/boot/grub/loopback.cfg` |
