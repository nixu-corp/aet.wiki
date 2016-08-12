After setting up the environment and possibly modifying it as well you are
finally ready to run the emulator. This is not difficult and you only need
to execute one command.


### Run command ###
---
```
bin/run-emulator.sh [Android SDK installation directory] [AVD name]
```
Where:

_Android SDK installation directory_ is the directory defined in _setup-tools.conf_

_AVD name_ is the name of the AVD you want to start


### Troubleshooting ###
---
* Virtualization has to be enabled from BIOS
* x86 emulation requires hardware acceleration, KVM must be properly installed
and usable. This means that running the android emulator within VirtualBox
is not possible!

---
[Previous](Setting-up-environment) - [Next](Examples)