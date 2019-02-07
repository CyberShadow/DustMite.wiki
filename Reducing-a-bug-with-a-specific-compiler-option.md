Let's say you have a program that compiles and runs fine when built with some compiler options, but crashes with others.

One common case of this is when enabling optimizations (`-O`) or inlining (`-inline`). 
Programs should behave identically whether or not these options were present (differing only in execution speed),
but bugs in the compiler's inliner or optimization passes might generate wrong code in some cases.

The steps are very similar to [[Reducing a regression between two D versions]], 
except we will be invoking the same compiler with different options instead of two different compiler versions.

To reduce the bug, our test script will need to compile and run the program with and without the problematic option.

As always, when using `rdmd`, don't forget to use `--force`, otherwise it may not detect that we're building the program with another compiler version.
Building and running is split up, to ensure the search is not side-tracked by a different segfault somewhere else (i.e. inside the compiler).

The test script should look something like this:

```bash
#!/bin/bash
set -e

rdmd --force --build-only program.d
./program

rdmd --force --build-only -O program.d
if ./program
then
    exit 1
else
    exit 0
fi
```
