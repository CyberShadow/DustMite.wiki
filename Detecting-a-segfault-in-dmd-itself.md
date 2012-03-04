```bash
#!/bin/sh

# arguments to dmd
DMDARGS="-debug -g ..."

OUTPUT=$(gdb --batch -ex "run $DMDARGS" -ex 'bt 30' dmd 2>&1)
echo "$OUTPUT" | egrep -q "in dwarf_typidx .+ at backend/dwarf\.c" # adapt for your needs, use fgrep if you don't need regexps
return $?
```
