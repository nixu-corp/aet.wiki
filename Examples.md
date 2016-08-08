Here is a few samples of how to run the script. Please refer to the [Setup](Setting-up-environment) and [Emulator detection evasion](Basic-modification-of-environment) sections before performing the following commands since there are configurations that have to be made.

---
Set up environment:
```
bin/setup-env.sh -e conf/setup-tools.conf
```

Create emulator detection resistant environment:
```
bin/setup-env.sh -m conf/modify-env.conf
```

Create emulator detection resistant environment with backup:
```
bin/setup-env.sh -m conf/modify-env.conf --backup
```

Combine setup and emulation detection resistant environment:
```
bin/setup-env.sh -e conf/setup-tools.conf -m conf/modify-env.conf
```
---
To run the script in silent mode, suppressing output: Add the `-s` flag.

**Note**: All of these commands are run from the root of the project

---
[Previous](Running-the-emulator)