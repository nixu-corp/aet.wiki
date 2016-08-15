This is the manual root detection evasion guide and it is an "online" guide, meaning that all changes are made during runtime. This requires that the emulator is working and that you are able to get a root adb shell.

### Start emulator
---
Here are the variable(s) used in the commands below:

`SDK_DIR` = The Android SDK installation directory

`AVD_NAME` = The name of an AVD (Android Virtual Device) you created

```
# Starting the emulator in the background
$ <SDK_DIR>/tools/emulator -avd <AVD_NAME> -partition-size 2047 &
$ <SDK_DIR>/platform-tools/adb wait-for-device
```


### Installation of root and evasion mechanisms
---
Variables used in the commands below:

`SDK_DIR` = Android SDK installation directory

`ROOT_DIR` = This project's root directory

```
# Install root
$ cd <SDK_DIR>/platform-tools/
$ ./adb shell mount -o rw,remount /system
$ ./adb push <ROOT_DIR>/bin/root/su /system/xbin/su
$ ./adb push <ROOT_DIR>/bin/root/su /system/xbin/surd
$ ./adb shell chmod 06755 /system
$ ./adb shell chmod 06755 /system/xbin/su
$ ./adb shell chmod 06755 /system/xbin/surd

# Install Cydia Substrate
# First we make sure to uninstall any old installation (if this is your first time you can skip this)
$ ./adb shell pm uninstall com.saurik.substrate
$ ./adb install <ROOT_DIR>/apks/Substrate.apk
$ ./adb shell /data/data/com.saurik.substrate/lib/libSubstrateRun.so do_link
$ ./adb shell am start -n com.saurik.substrate/.SetupActivity

# Install custom Cydia Substrate extension
$ ./adb shell pm uninstall com.nixu.substraterootdetectionevasion
$ ./adb install <ROOT_DIR>/apks/DetectionEvader.apk

# Install other apks
$ ./adb shell pm uninstall com.nixu.rootdetection
$ ./adb install <ROOT_DIR>/apks/RootDetector.apk
$ ./adb shell pm uninstall com.nixu.hideroot
$ ./adb install <ROOT_DIR>/apks/hidesubinary.apk

# Reboot AVD
$ ./adb shell su -c setprop ctl.restart zygote
$ ./adb wait-for-device
```

### What do I do now?
---
From here you can switch over to your emulator and try out the APKs you just installed. With `RootDetector` you can see how well the Substrate extension was able to hide the root footprint. `hidesubinary` is used to hide the su binary by renaming it. Some applications  checks for the su binary file to determine if you have rooted your phone. The Substrate extension actually already hides the su binary file by hooking into Java's `java.io.File.exists()`, but if the application checks for the binary another way that cannot be hooked you can use `hidesubinary` to hide it.

Once you have checked that everything works you are all set and you can install your own root checking apps and use `hidesubinary` to hide the su binary, start the app, and after startup just reveal it again so that it can be used.