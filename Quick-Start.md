Here is a minimalist build script

```c
#define SB_IMPL
#include "sb.h"


int main(int argc, char* argv[]) {

    sb_BUILD(argc, argv) {
        sb_EXEC() {
            sb_add_file("test.c");

            sb_link_library("vulkan");

            sb_set_out("testapp");
            sb_set_optmize(0);
            sb_export_command();
        }
    }
    return 0;
}
```

On display are two core macros used by SimpleBuild. All SimpleBuild scripts start with
`sb_BUILD(argc, argv)`. This wrapper macro is used to initialize the build script and
when it exits it runs all the queued commands.

The `sb_BUILD` macro can also be replaced with `sb_build_start()`, `sb_build_end()`, and `sb_autobuild`.

The second core macro is the `sb_EXEC` macro. This marks the beginning of executable specific sections.
Within the braces you can add files, headers, options, libraries, and enable options like generating a compile_commands.json
file, or incrementally building the executable.