The setup of the emulation environment can be issued by one simple command.
But before you go ahead and run it there are a few modifications you will
have to make to customize the installation.
* [Modify configuration file](#modify-configuration-file)
* [Modify AVD definition files](#modify-avd-definition-files)
* [Run the command](#run-command)


### Modify configuration file ###
---
* Open _conf/setup-tools.conf_ in your favourite text editor
* Modify the configuration file as described below
* Save and exit

#### Download dir ####
This is the directory where all the files that the script downloads is being
downloaded to. At the end of the execution of the script these will be deleted.
You can change the default value if you want but it is not necessary.

#### Android Studio installation directory ####
This is the directory where Android Studio will be installed to. The script
will create the folder in case it does not exist. An installation path
suggestion would be _/home/user/android-studio/_.

#### Android SDK installation directory ####
This is the directory where Android SDK will be installed to. The script
will create the folder in case it does not exist. An installation path
suggestion would be _/home/user/android-sdk/_.

#### Android API's ####
Here you specify which API's to install with your environment. Check the
formatting instructions found in the configuration file.

#### Google's API's ####
Here you specify which API's to install with your environment. If you are
planning on emulating a google device you will need this.

#### Android platform architecture ####
These specify architectures that should be installed. They are needed when
creating AVD's with the tag _default_. (More on it later)

#### Google platform architecture ####
These specify architectures that should be installed. They are needed when
creating AVD's with the tag _google\_apis_. (More on it later)

#### AVD configuration files ####
These are filenames for configuration files that define AVD's. You will soon
modify these as well. You can leave the default values as they are for now.
Please note that these are only base names, not full absolute paths like the
rest of the path values above and all of the files are to be contained within
the conf/ folder.


### Modify AVD definition files ###
---
* Open _conf/TestName-avd.conf_ in your favourite text editor
* Modify the configuration file as described below
* Save and exit

#### Name ####
This will be the name of your AVD, it must be unique, any AVD setup
with the same name as an existing AVD will be discarded and not installed.

#### Target ####
This is the target API that this device will be using, please check that
you install(ed) the needed api specified in the setup configuration file.

#### Tag ####
This will be _google\_apis_ for Google devices and _default_ for other

#### ABI ####
This (Application Binary Interface) can for example be _x86_ or _x86\_64_.
Check that you install(ed) the needed platform architecture specified in
the setup configuration file.


### Run command ###
---
Now that everything is setup correctly, you can go ahead and run the following
command:
```
bin/setup-env.sh --environment conf/setup-tools.conf
```
**Important**: Remember that the script must have the right access to the files and folders
specified in the configuration file, so if the folder is only accessible to
the super user, run the script with root privileges.


### Troubleshooting ###
Did something go wrong? Here are a few suggestions.
* Read the output of the script, it will guide you in the right direction
* Check that all the values in the configuration file are correct

---
[Next](Running-the-emulator)