# nalap

Disk image partition inspector CLI: nalap reads a raw image or device and describes its layout without mounting anything.

## When it helps

You have a 32 GB card image from a failing appliance and need to know what is on it. Or a bootable stick refuses to boot and you want to see whether the table is damaged. Mounting unknown media is risky and often fails anyway.

## Usage

```sh
nalap card.img
```

```
table     GPT (protective MBR present, backup header OK)
 #  start      size      type          filesystem  label
 1  2048       256 MiB   EFI system    vfat        BOOT
 2  526336     8 GiB     Linux         ext4        rootfs
 3  17303552   21.7 GiB  Linux         unknown
gaps      1.0 MiB before first partition
```

## Checks performed

Both copies of a GPT are read and compared by their checksums. Partitions that overlap or extend past the end of the image are reported, which is the usual sign of a copy that stopped early. Alignment to one mebibyte is verified, since misaligned partitions slow flash storage.

For each region nalap looks for known superblocks, naming ext, XFS, Btrfs, FAT, NTFS, swap and LUKS containers. Unknown means exactly that and may indicate raw data, encryption without a header or damage.

## Recovering a lost table

`--hunt` walks the whole image looking for filesystem superblocks and proposes a table that would contain them. It writes the proposal as a script for `sfdisk` and applies nothing. Work on a copy when you try it.

## Install

Written in Nim against the standard library. `nim c -d:release nalap.nim` yields one executable. Reading a block device needs root; reading an image file does not.

## Flags

| Flag | Effect |
|---|---|
| `--json` | machine readable layout |
| `--extract 2 out.img` | copy one partition to its own file |
| `--sector 4096` | override the logical block size |
| `--hex 0 512` | dump a byte range with offsets |

## Exit status

0 layout consistent, 1 warnings such as misalignment, 2 damaged or missing table.

## Safety

The input is opened read only and no option writes to it. When a drive is physically failing, image it first with a tool built for that job, because every extra read may be its last. nalap then works on the image at leisure.

It does not look inside filesystems, so it cannot list files or recover deleted ones. Logical volume managers and software RAID members are recognised by their signature only; assembling them is a separate task. Sector size mistakes produce nonsense offsets, so if the figures look eight times too small, try the override.

## Reading the numbers

Start and size are shown in sectors and human units so that either can be pasted into another command. To mount one partition yourself, multiply the start by the sector size and pass it as the offset option, read only. `--mount-hint` prints that line for each region without running it. For images produced on single board computers, expect a small FAT partition followed by one large Linux partition, often with a surprising amount of unallocated space at the end that a first boot was meant to claim.
