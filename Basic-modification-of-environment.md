**Note**: If you have not setup your environment, please do so. You can use the
[setup guide](Setting-up-environment) as a reference.


### Edit configuration file ###
---
Open `conf/emulation-detection-evasion.conf` in your favourite text editor and modify the it as described below.

`system_img_dir_file` = _This is the file containing the paths to the system image directories. Note
that this does not contain the paths themselves, but a file containing them.
Just change the `<project root>` tag to the project root folder._

`backup_directory` = _This directory is used to backup the state of the ramdisk and system disk image
before making any modifications to them. This is useful if you want to be able
to revert back to this earlier state. You can change the directory to your
liking but the default value should suffice._

`backup_filename_postfix` = _If a postfix is specified then it will be used, otherwise a timestamp will be used._

`ramdisk_modification_file` = _Path to a file describing the changes that are to be made to the ramdisk disk
image. Just change the `<project root>` tag to the project root folder._

`system_modification_file` = _Path to a file describing the changes that are to be made to the system disk
image. Just change the `<project root>` tag to the project root folder._

### Edit system image directory file
---
Open `conf/sysimgs.txt` in your favourite text editor

Here you specify which system images are to be modified. Each line corresponds
to a system image directory.


### Execute command ###
---
After modifying the configuration file you can run the following command:
```
bin/setup-env.sh --emulator conf/emulation-detection-evasion.conf
```
**Important**: Remember that the script must have the right access to the files and folders
specified in the configuration file, so if they only are accessible to
the super user, run the script with root privileges.

### Troubleshooting ###
---
Did something go wrong? Here are a few suggestions.
* Read the output of the script, it will guide you in the right direction
* Check that all the values in the configuration file are correct
