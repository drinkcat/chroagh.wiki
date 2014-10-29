### Fetch and extract the criat branch

First, make sure to delete all subfolders in your `Downloads` folder that start with `drinkcat-chroagh`.

```
cd ~/Downloads
wget https://api.github.com/repos/drinkcat/chroagh/tarball/criat -O chroagh.tar.gz
tar xvf chroagh.tar.gz
cd drinkcat-chroagh-*
```

The rest of the instructions need to be run from that directory.

### Install the new extension

First, go to [chrome://extensions](chrome://extensions) and disable the existing extension, then install the [test extension](https://chrome.google.com/webstore/detail/crouton-integration/kaomimdmdcfdapbjhbomefbbfoaghddn).

### Install a chroot with criat/xiat

I do not recommend running xiat on an existing chroot yet, but you can create a new one with

```
sudo sh installer/main.sh -r trusty -n trusty.xiat -t xiat,xfce
```

Please test other releases, and other targets, and tell us what you think, bugs you encounter, etc.

### Caveats

On top of the issues mentioned in https://github.com/dnschneid/crouton/pull/1144:
 - No 3D (or even 2D) acceleration. So no games, sorry.
 - Do not mix criat and non-criat chroots. At the very least, start criat chroots _before_ non-criat ones. This will work eventually when non-criat chroots are updated.

### Feedback

Submit feedback either on:
 - https://github.com/dnschneid/crouton/pull/1144, or
 - https://github.com/drinkcat/chroagh/issues