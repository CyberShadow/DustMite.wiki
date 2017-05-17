### Coreutils [timeout](http://www.gnu.org/software/coreutils/manual/html_node/timeout-invocation.html) command
Replace `testdir` with your test directory and `sleep 60` with your test command:
```bash
dustmite testdir "timeout -k 30s 30s sleep 60"
```

(On OSX: with Homebrew, 'brew install coreutils' and 'dustmite testdir "gtimeout 30s sleep 60"',
or with Macports, 'port install timeout' and 'dustmite testdir "timeout 30s sleep 60"')

You can also use a script as the test command:
```bash
dustmite testdir "timeout -k 30s 30s ./testscript.sh"
```
