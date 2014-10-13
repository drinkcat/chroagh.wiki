It is now possible to install chroot in a separate partition. This has the advantage of making the chroots immune to powerwash or accidental switching to non-developer mode (be it by cats, significant others, children, cousins... [1]).

The disadvantages are:
* The stateful partition is split in 2 parts. One part contains your Chromium profile and Downloads folder, the other the crouton chroots. This inevitably wastes some disk space.
* Pressing space during boot, and switching back to non-developer mode, does not restore the Chromebook to a pristine state (You need to run some crouton scripts, or use a recovery USB is needed)

## Step-by-step instructions

### Fetch and extract the separate_partition branch

First, make sure to delete all subfolders in your `Downloads` folder that start with `drinkcat-chroagh`.

```
cd ~/Downloads
wget https://api.github.com/repos/drinkcat/chroagh/tarball/separate_partition -O chroagh.tar.gz
tar xvf chroagh.tar.gz
cd drinkcat-chroagh-*
```

The rest of the instructions need to be run from that directory.

### Backup existing chroots

First, save all your existing work, and exit all running chroots.

Backing up all existing chroots to external media is recommended: This allows the stateful partition to be shrunk to a smaller size.

The list of chroots can be obtained with `ls /usr/local/chroots`, then, backing up and deleting the chroots is performed using:
```
sudo edit-chroot -f "/media/remove/USB Drive/..." -b [list of chroots]
sudo delete-chroot [list of chroots]
```
WARNING: You are responsible for checking that chroots are backed up properly before deleting them (e.g. by trying to restore them).

### Create the crouton partition

NOTE: Make sure all your current work is saved, and you should backup the contents of the Downloads folder, just in case something goes wrong.

To create a crouton partition with the default parameters (2500 MB for the stateful partition, the reset for crouton):
```
sudo sh installer/main.sh -S
```

You can specify the size of the stateful partion or crouton partition by using respectively `-s XX` or `-c XX`, where `XX` is a size in MB, the rest of the available size being allocated to the other partition.

crouton will complain if specified sizes cannot be satisfied, then reconfirm the partition sizes. Follow the instructions: you Chromebook will switch to console mode, the stateful partition resized, then it will prompt you to press enter to reboot.

### Restore the chroots

To restore the chroots, run, for each backup file:
```
sudo sh installer/main.sh -f /path/to/backup_tarball.tar.gz
```

WARNING: Do not use `edit-chroot` for this purpose! (actually, you can use `edit-chroot` from the second chroot onwards)

### Use the chroots

The scripts work as usual: crouton detects if the partition is present, and uses those, so you can use:
`sudo enter-chroot`, `sudo startxfce4`, as usual.

## Disaster recovery

So, somebody wiped your Chromebook, or you decided to downgrade channel. You will not be able to use `enter-chroot` and `start*`, but you can easily restore these with:

`sudo sh installer/main.sh -b`

## Remove the partition

Want to get rid of crouton? Sure!

```
sudo sh installer/main.sh -S -d
```

Or use a [recovery USB](https://support.google.com/chromebook/answer/1080595?hl=en).

## Access chroots in the stateful partition

If you did not follow this guide thoroughly, you may still have chroots in /usr/local/chroots. You can still access them by adding `-c /usr/local/chroots` to `enter-chroot` and other commands.

## Compatibility with master crouton

If you created the partition, but went back to master crouton, you can still access your chroots in the separate partition, using the following commands.

First, make sure the mount point exists:
```
sudo mkdir -p /var/crouton
```

Then, figure out your root device:
```
rootdev -d -s
```

It will be `/dev/sda` on Intel-based Chromebooks, `/dev/mmcblk0` on ARM ones. Now, mount the partition, using either of these 2 commands:
```
sudo mount /dev/mmcblk0p13 /var/crouton
sudo mount /dev/sda13 /var/crouton
```

You can then access your chroots with `sudo enter-chroot -c /var/crouton/chroots -n chroot_name`

## Technical details

FILL ME

***

[1] Yes, we've heard of all of these... including the cat.