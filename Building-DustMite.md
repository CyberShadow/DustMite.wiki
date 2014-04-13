Building DustMite from source should be straightforward given a working D2 compiler, since it has no external dependencies (besides Phobos).

However, the current DMD release, v2.054, [has a bug](http://d.puremagic.com/issues/show_bug.cgi?id=6395) which is triggered if `dsplit.d` is specified before `dustmite.d` on the command line. Thus, you have to manually specify the files in the right order instead of using `dmd *.d`:

```
git clone https://github.com/CyberShadow/DustMite.git
cd DustMite
dmd dustmite.d splitter.d
```
