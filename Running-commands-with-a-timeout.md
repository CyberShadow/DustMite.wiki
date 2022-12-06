# Coreutils [timeout](http://www.gnu.org/software/coreutils/manual/html_node/timeout-invocation.html) command

During a reduction it can happen that a variant is produced that never finishes. Unless you are actively reducing for this condition, you'll probably want DustMite to ignore this variant, which is why the `-s 0` option is used to change the default error code from `124` to `0`. If the process is seriously locked up it won't likely react to the default `EXIT` signal, and require a `KILL` signal as well, which is accomplished with the `-k 30s` option. It can happen that the OS needs some time to completely kill the process (especially on Windows); If DustMite would continue with the next iteration before that, an error like `The process cannot access the file because it is being used by another process` would occur. To prevent that, the `KILL` signal can be emitted a few seconds _before_ the `EXIT` signal would be sent, like so: `-k 30s 35s`.

Replace `testdir` with your test directory and `sleep 60` with your test command:
```bash
dustmite testdir "timeout -s 0 -k 30s 35s sleep 60"
```

You can also use a script as the test command:
```bash
dustmite testdir "timeout -s 0 -k 30s 35s ../testscript.sh"
```

## Mac OS X
With Homebrew:
```bash
brew install coreutils
dustmite testdir "gtimeout -s 0 -k 30s 35s ../testscript.sh"
```
or with Macports:
```bash
port install timeout
dustmite testdir "timeout -s 0 -k 30s 35s ../testscript.sh"
```

## Windows
If you have installed Git, the `timeout` command is likely available as `c:\Program Files\Git\usr\bin\timeout.exe`.
```bat
dustmite testdir "\"c:\Program Files\Git\usr\bin\timeout.exe\" -s 0 -k 30s 35s ..\testscript.bat"
```
