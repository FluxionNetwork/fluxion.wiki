To have fluxion automatically load flags on startup, do the following.
Make a file called `preferences.sh` on the fluxion directory with the following content:
```
#!/bin/bash

# export FLUXIONAuto=1
# export FLUXIONDebug=1
# export FLUXIONWIKillProcesses=1
# export FLUXIONWIReloadDriver=1
```
Then make it executable with:
```
chmod u+x preferences.sh
```
Now, fluxion will automatically load flags and may be invoked without them: `./fluxion.sh`