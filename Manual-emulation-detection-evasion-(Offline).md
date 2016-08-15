This is the "offline" part of the emulation detection evasion guide. This means that all changes that are made are permanent and on-disk. You have the option of backing up the files you modify to easily revert back to them if you are not happy with the changes.

### Preparations
---
The first thing you need to do is to locate the system image folder that you want to modify. They can be found under the `system-images/` directory in the Android SDK installation directory. The directory will contain the `ramdisk.img` and `system.img` files that you will modify.

### Ramdisk image modification
---
The `ramdisk.img` file is actually a gzip file and not a file system image like `system.img`, thus we will use `gzip` to unzip, then modify some files and finally use a combination of the `mkbootfs` binary and `gzip` to pack it back together. If you want you can backup the files we are about to modify to be able to restore the changes later.

Here are the variable(s) used in the commands below:

`RAMDISK_PATH` = Path to the ramdisk file

`ROOT_DIR` = The path to the root of this project

```
# Decompress ramdisk
$ mkdir /tmp/ramdisk/
$ cd /tmp/ramdisk/
$ gzip -dc <RAMDISK_PATH> | cpio -i

# Backup build.prop file (Optional)
$ cp build.prop ~/build.prop.bak

# Use your favourite text editor
$ <vim/emacs/nano/ed> build.prop
...
ro.secure=1
ro.bootimage.build.fingerprint=fingerprint
...

# Compress ramdisk
$ <ROOT_DIR>/bin/mkbootfs /tmp/ramdisk/ | gzip > <RAMDISK_PATH>

# Clean up
$ rm -r /tmp/ramdisk/
```

### System image modification
---
The next step should be pretty straight forward. We will just mount the file system image named `system.img` and modify it while mounted and then unmount it. The process is quite similar to the ramdisk modification. Once again you can backup if you want to revert to an earlier state.

Here are the variable(s) used in the commands below:

`SYSTEMIMG_PATH` = The path to the system image file, should be identical to the path for the ramdisk, except for the ending.


```
# Mount system image
$ mkdir /tmp/mount-system/
$ sudo mount <SYSTEMIMG_PATH> /tmp/mount-system/
$ cd /tmp/mount-system/

# Backup default.prop file (Optional)
$ cp default.prop ~/default.prop.bak

# Use your favourite text editor
$ <vim/emacs/nano/ed> default.prop
...
ro.build.host=host
ro.build.fingerprint=fingerprint
ro.build.product=product
ro.build.type=user
ro.product.name=name
ro.product.manufacturer=known
ro.product.brand=Android
ro.product.device=device
ro.product.model=model
ro.product.board=board
...

# Unmount system image
$ sudo umount /tmp/mount-system/

# Clean up
$ rm -r /tmp/mount-system/
```