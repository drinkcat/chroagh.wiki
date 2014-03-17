It is now possible to install chroot in a separate partition. This has the advantage of making the chroots immune to powerwash or accidental switching to non-developer mode (be it by cats, significant others, children, cousins [1]).

The disadvantages are:
* The stateful partition is split in 2 parts. One part contains your Chromium profile and Downloads folder, the other the crouton chroots. This inevitably wastes some disk space.
* Pressing space during boot, and switching back to non-developer mode, does not restore the Chromebook to a pristine state (runnning scripts provided by crouton, or a recovery USB is needed)

## Step-by-step instructions

### Backup existing chroots

First, save all your existing work, and exit all running chroots.

Backing up all existing chroots to external media is recommended: This allows the stateful partition to be shrunk to a smaller size.

The list of chroots can be obtained with `ls /usr/local/chroots`, then, backing up and deleting the chroots is performed using:
```
sudo edit-chroot -f "/media/remove/USB Drive/..." -b [list of chroots]
sudo delete-chroot [list of chroots]
```
WARNING: You are responsible for checking that chroots are backed up properly (e.g. by trying to restore them).

### Create the crouton partition

NOTE: Make sure all your current work is saved, and you should backup the contents of the Downloads folder, just in case something goes wrong.

To create a crouton partition with the default parameters (2500 MB for the stateful partition, the reset for crouton):
```
sudo sh installer/main.sh -S
```

You can specify the size of the stateful partion or crouton partition by using respectively `-s XX` or `-c XX`, where `XX` is a size in MB, the rest of the available size being allocated to the other partition.

crouton will complain if specified sizes cannot be satisfied, then reconfirm the partition sizes. Follow the instructions: you Chromebook will switch to console mode, the stateful partition resized, then it will prompt you to press enter to reboot.

### Restore the chroots

TODO: Use installer to restore (not edit-chroot!)

## Disaster recovery

`sudo installer/main.sh -b`

## Remove the partition

Want to get rid of crouton? Sure!

```
sudo sh installer/main.sh -S -r
```

Or use a recovery USB.

## Compatibility with mainline crouton

Tell beta-testers how to use the partition with master crouton, if they want to do that.

## Technical details

***

[1] Yes, we've heard of all of these... including the cat.