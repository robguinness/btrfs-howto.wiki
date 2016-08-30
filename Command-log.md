Formatting new ~1TB disk:

`sudo mkfs.btrfs /dev/sda`

Show details for btrfs filesystems:

`sudo btrfs filesystem show`

Mount new drive:

`sudo mount /dev/sda /mnt`

Show more details about mounted btrfs volume:

`sudo btrfs filesystem df /mnt`


