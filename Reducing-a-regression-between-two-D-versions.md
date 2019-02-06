Let's say you have a program that compiles and runs fine on one D version, but segfaults on another.

To start, you'll need to have both D versions installed at the same time. One easy and universal way to do it is to use [dvm](https://github.com/jacob-carlborg/dvm).

Install dvm and the two D versions. Note that if you have a system-wide install of D, it might conflict with your local ones (the linker may use libphobos2.a from /usr/lib/), so uninstall (or rename the library) if you run into any linking problems.

Our test script will need to compile and run the program with both D versions. You can't use `dvm use` in a script (it won't affect the script's environment), so we'll source DVM's environment scripts instead.

When using `rdmd`, don't forget to use `--force`, otherwise it may not detect that we're building the program with another compiler version.

The test script should look something like this:

```bash
#!/bin/bash
set -e

source ~/.dvm/env/dmd-2.059
rdmd --force program.d 2>&1 > /dev/null

source ~/.dvm/env/dmd-2.060
set +e
rdmd --force program.d 2>&1 > /dev/null
if [ $? -eq 139 ]; then
    exit 0
else
    exit 1
fi
```
