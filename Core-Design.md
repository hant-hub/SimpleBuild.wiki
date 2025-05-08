SimpleBuild is built around an immediate mode style API which is
converted to a command list that can be executed in parallel.

All scripts begin with `sb_BUILD`. This macro initializes the command list,
and will enable auto rebuild, which detects updates in the build script
and will automatically rebuild it.

```c
int main(int argc, char* argv[]) {
    sb_BUILD() {
        ...
    }
}
```

The above script is equivalent to the following:

```c
int main(int argc, char* argv[]) {
    sb_build_start();
    sb_autobuild(argc, argv, __FILE__);

    ...

    sb_build_end();
}
```

