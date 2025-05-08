SimpleBuild is built around an immediate mode style API which is
converted to a command list that can be executed in parallel.

## sb_BUILD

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

## sb_CMD

The next core macro is the `sb_CMD` macro. Other macros like `sb_EXEC` are just wrappers
that call `sb_CMD` and perform additional tasks.

Here is an example of compiling a program using the `sb_CMD` macro.

```c
int main(int argc, char* argv[]) {
    sb_BUILD() {
        sb_CMD() {
            sb_cmd_main("gcc");
            sb_cmd_arg("main.c");
            sb_cmd_opt("o");
            sb_cmd_arg("app");
        }
    }
}
```
