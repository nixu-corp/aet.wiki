**Note**: If you have not setup your environment, please do so. You can use the
[setup guide](Setting-up-environment) as a reference.


The basic modification process consists of editing a few configuration files
and running one command and it resembles the environment setup process.
* [Modify configuration file](#modify-configuration-file)
* [Modify system image directory file](#modify-system-image-directory-file)
* [Run command](#run-command)


### Modify configuration file ###
---
* Open _conf/modify-env.conf_ in your favourite text editor
* Modify configuration file as described below
* Save and exit

#### System image directory file ####
This is the file containing the paths to the system image directories. Note
that this does not contain the paths themselves, but a file containing them.
Just change the _<project root>_ tag to the project root folder.

#### Backup directory ####
This directory is used to backup the state of the ramdisk and system disk image
before making any modifications to them. This is useful if you want to be able
to revert back to this earlier state. You can change the directory to your
liking but the default value should suffice.

#### Ramdisk modification file ####
Path to a file describing the changes that are to be made to the ramdisk disk
image. Just change the _<project root>_ tag to the project root folder.

#### System modification file ####
Path to a file describing the changes that are to be made to the system disk
image. Just change the _<project root>_ tag to the project root folder.


### Modify system image directory file ###
---
* Open _conf/sysimgs.txt_ in your favourite text editor
* Modify lines according to the instructions in the file
* Save and exit

Here you specify which system images are to be modified. Each line corresponds
to a system image directory.


### Run command ###
---
After modifying the configuration file you can run the following command:
```
bin/setup-env.sh --environment conf/modify-env.conf
```
**Important**: Remember that the script must have the right access to the files and folders
specified in the configuration file, so if they only are accessible to
the super user, run the script with root privileges.

### Troubleshooting ###
Did something go wrong? Here are a few suggestions.
* Read the output of the script, it will guide you in the right direction
* Check that all the values in the configuration file are correct
