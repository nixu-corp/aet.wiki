### Offline on-disk changes ###
---
By enabling the backup feature of the script you can use it to revert back to an older state of the disk image. This means that you **must** remember to make a backup if you are going to wanna revert back to it. The backup takes the two files it modifies, _ramdisk.img_ and _system.img_, and makes a backup file for each of them and stores the old values in them before modifying them. You make a backup by using the `--backup` or `-b` flag. Remember also that you can change the backup directory if you want.

Because you can specify the modification file when modifying the environment we can use this to revert back. Think of it like you are modifying back the old values. This is accomplished by just supplying the right modification file to the script. You do this by editing the _modify-env.conf_ file. There you will modify the `ramdisk_modification_file` and `system_modification_file` values to the correct **backup file** found in your **backup directory**.

### Example ###
---
First we backup and modify the environment:
```
bin/setup-env.sh --emulator conf/emulator-detection-evasion.conf --backup
```

Then we open the `emulator-detection-evasion.conf` file and edit the lines:
```
ramdisk_modification_file=<backup directory>/<ramdisk_backup_file>
system_modification_file=<backup directory>/<system_backup_file>
```
Where,

`backup directory` = The same as the one that is specified a few lines above.

`ramdisk_backup_file` = default.prop + postfix

`system_backup_file` = build.prop + postfix

And after that:
```
bin/setup-env.sh --emulator conf/emulator-detection-evasion.conf
```

### Tips & Tricks ###
---
* Create a different _modify-env.conf_ configuration file named eg. `revert-env.conf` where you have specified the modification files. This makes it easier to revert changes since you don't need to edit any files, just supply the script another configuration file.  
But this also means that the `backup_filename` must be set, otherwise the backup filename will be a combination of backup file type (ramdisk or system) and a timestamp. This will of course not work with your static backup filename in your _revert-env.conf_ file
* Always first make a backup, just in case you ever need it. There is no need to backup everytime, but it is a good habit to always backup the first time.