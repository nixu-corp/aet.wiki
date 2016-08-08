**Note**: If you have not setup your environment, please do so. You can use the
[setup guide](Setting-up-environment) as a reference.

As the [contributing](Contribute) page states, the project is made modular
to ease customization. This page will describe the ways you can customize
the script to your liking. If you are looking for ways of integrating this
project into some other project, please refer to the [integrate](Integration)
wiki page instead.

More on the modular design can be found on the integrate wiki page.

### Multiple configurations ###
---
Because you have to specify the configuration files at the command line
it enables you to create different configuration files and switch between
them as you like. This feature makes it easier to distribute the software
with different configuration files instead of having to edit said files.
All you have to remember if you change file names is to point to the right
files in the configuration files.


### Custom modifications ###
---
While the defaults changes a lot of things in your environment you might want
to control what the scripts modifies. All you have to do is edit the right
file. The key-value pairs in _conf/ramdisk-modifications.txt_ will affect
the **ramdisk.img** file, while _conf/system-modifications.txt_ will affect
the **system.img** file.


### Configuration file layout ###
---
_setup-tools.conf_: Used by **setup-tools.sh**

_TestName-avd.conf_: Used by **install-avds.sh**, referred by _setup-env.conf_

_TestName2-avd.conf_: Used by **install-avds.sh**, referred by _setup-env.conf_

_modify-env.conf_: Used by **modify-env.sh**

_sysimgs.txt_: Used by **modify-ramdisk-image.sh** and **modify-system-img.sh**,
referred by _modify-env.conf_

_ramdisk-modifications.txt_: Used by **modify-ramdisk-img.sh**, referred by _modify-env.conf_

_system-modifications.txt_: Used by **modify-system-img.sh**, referred by _modify-env.conf_