This page describes the procedure for setting up the environment manually. Whether it is because you are running Windows or Mac or just want to see what the scripts do quickly or are having trouble with the automated scripts, this page is for you. This guide is split into steps corresponding to each one of the scripts.

### Step 1: Prerequisites ###
---
**Install Java**

For Linux (Debian, Ubuntu):
```
$ sudo apt-get install openjdk-8-jdk
```

For Windows:

- [Download][1] Oracle's Java
- Double-click installer (.exe)


For Mac OS X:

- [Download](1) Oracle's Java
- Double-click disc image (.dmg) and install

Verify installation by issuing the following command:
```
$ java -version
```

### Step 2 (Optional): Install Android Studio ###
---
This step is optional and not needed for the emulation to work. But it is encouraged to install it since development is much easier with an IDE aimed for Android development. Also, CLI has been deprecated so using Android Studio is the preferred way.

**[Download][2] Android Studio**

**Install Android Studio**

For Linux (terminal):
```
$ cd ~/Downloads                                               # Navigate to download folder
$ sudo unzip android-studio-ide-<version>-linux.zip -d /opt    # Replace the filename with your downloaded zip filename
```

For Windows:
- Double-click _android-studio-bundle-\<version\>-windows.exe_

For Mac OS X:
- Double-click _android-studio-ide-\<version\>-mac.dmg_
- Drag Android Studio icon and drop it onto the Applications folder

### Step 3: Install Android SDK ###
---
If you have Android Studio installed, just run it and follow the instructions. Otherwise, keep reading.

**[Download][2] Android SDK (This time, choose command-line tools only)**

**Install Android SDK**

For Linux:
```
$ cd ~/Downloads
$ tar -zxvf android-sdk_<version>-linux.tgz /home
```

For Windows:
- Double-click installer (_installer_\<version\>-windows.exe_)

For Max OS X:
- Unzip zip file (_android-sdk_\<version\>-mac.zip_) to your home folder

### Step 4: Install Android SDK packages ###
---
**Open SDK manager**

The preferred way is to open up Android Studio and launch SDK Manager GUI from there. The deprecated CLI way of doing it follows:

For Linux:
```
$ cd /home/android-sdk/tools/
$ ./android
```

For Windows:
```
> cd C:\Users\<username>\AppData\Local\Android\sdk\tools\
> android.bat
```

For Mac OS X:
```
$ cd /Users/<username>/android-sdk/tools/
$ ./android
```

**Use GUI to download and install packages, tools and system images**

You will at least need
- tools
- platform-tools
- build-tools

After these you can install system images and APIs as you like

### Step 5: Create an AVD ###
---
**Open AVD Manager**

The preferred way is to open up Android Studio and launch AVD Manager GUI from there. The deprecated CLI way of doing it follows:

For Linux:
```
$ cd /home/android-sdk/tools/
$ ./android avd
```

For Windows:
```
> cd C:\Users\<username>\AppData\Local\Android\sdk\tools\
> android.bat avd
```

For Linux:
```
$ cd /Users/<username>/android-sdk/tools/
$ ./android avd
```

**Use GUI to create an Android Virtual Device**

Remember that you need to install system images before creating AVDs!

### Final words ###
---
Now you have installed the Android SDK and you can verify the installation by firing up one of the AVDs you created, either from the AVD Manager or from the terminal:
```
$ cd /home/android-sdk/tools/
$ ./emulator -avd <AVD name>
```

<!-- Links -->
[1]: http://www.oracle.com/technetwork/java/javase/downloads/index.html
[2]: https://developer.android.com/studio/index.html#downloads