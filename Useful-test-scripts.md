##Detecting a specific segfault
###Bash (Linux/Posix only)
Note: This script expects a core dump to be written to a `core` file.
See [ulimit](http://aplawrence.com/Linux/limit_core_files.html) for more information.

```bash
#!/bin/sh
BINARY="test" #the binary to test
SEGFUNC="_aaDelX" #the function where the segfault occurs (as in the gdb backtrace!)
dmd test.d -of$BINARY 2>/dev/null #Your compile command

echo $(sh -c "./$BINARY" 2>&1) | grep -q "Segmentation fault" #Make sure there was a segfault
if [ $? -eq 0 ]
then
    gdb --batch -ex 'backtrace' $BINARY core 2>&1 | grep -q "#0 .* in $SEGFUNC"
    if [ $? -eq 0 ]
    then
        return 0
    else
        return 1
    fi
else
    return 1
fi
```
###Bash (alternative without core files)
```bash
#!/bin/sh
BINARY="test" #the generated binary to test
SEGFUNC="D main ()" #the function where the segfault occurs (as in the gdb backtrace!)
dmd test.d -of$BINARY 2>/dev/null #Your compile command

OUTPUT=$(gdb --batch -ex 'run' -ex 'backtrace' ./$BINARY 2>&1)
echo "$OUTPUT" | grep -q "Program received signal SIGSEGV, Segmentation fault." #Make sure there was a segfault
if [ $? -eq 0 ]
then
    echo "$OUTPUT" | grep "#0"| grep -q " in $SEGFUNC"
    if [ $? -eq 0 ]
    then
        return 0
    else
        return 1
    fi
else
    return 1
fi
```
##Running commands with a timeout
###Coreutils [timeout](http://www.gnu.org/software/coreutils/manual/html_node/timeout-invocation.html) command
Replace `testdir` with your test directory and `sleep 60` with your test command:
```bash
dustmite testdir "timeout -k 30s 30s sleep 60"
```

You can also use a script as the test command:
```bash
dustmite testdir "timeout -k 30s 30s ./testscript.sh"
```

##Suppressing the standard "Program has stopped working" dialog on Windows
The following D program will launch another program with the general protection fault error dialog disabled.
```d
import std.process;

extern(Windows) void SetErrorMode(int);
enum : uint { SEM_FAILCRITICALERRORS = 1, SEM_NOGPFAULTERRORBOX = 2 }

void main(string[] args)
{
	SetErrorMode(SEM_FAILCRITICALERRORS | SEM_NOGPFAULTERRORBOX);
	spawnvp(P_WAIT, args[1], args[1..$]);
}
```
