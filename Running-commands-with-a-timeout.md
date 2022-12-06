# Coreutils [timeout](http://www.gnu.org/software/coreutils/manual/html_node/timeout-invocation.html) command

During a reduction it can happen that a variant is produced that never finishes. Unless you are actively reducing for this condition, you'll probably want DustMite to ignore this variant, which is why the `-s 0` option is used to change the default error code from `124` to `0`. If the process is seriously locked up it won't likely react to the default `EXIT` signal, and require a `KILL` signal as well. Options `-k 5s 30s` will send the process the `EXIT` signal after 30 seconds and the `KILL` signal after an additional 5 seconds.

Replace `testdir` with your test directory and `sleep 60` with your test command:
```bash
dustmite testdir "timeout -s 0 -k 5s 30s sleep 60"
```

You can also use a script as the test command:
```bash
dustmite testdir "timeout -s 0 -k 5s 30s ../testscript.sh"
```

## Mac OS X
With Homebrew:
```bash
brew install coreutils
dustmite testdir "gtimeout -s 0 -k 5s 30s ../testscript.sh"
```
or with Macports:
```bash
port install timeout
dustmite testdir "timeout -s 0 -k 5s 30s ../testscript.sh"
```

## Windows
If you have installed Git, the `timeout` command is likely available as `c:\Program Files\Git\usr\bin\timeout.exe`.
```bat
dustmite testdir "\"c:\Program Files\Git\usr\bin\timeout.exe\" -s 0 -k 5s 30s ..\testscript.bat"
```
