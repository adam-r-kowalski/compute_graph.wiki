# Build a binary

To debug a single unit test, specify the corresponding source file to the zig compiler as well as specifying the name of the test to filter on.

```bash
zig test src/eager/add.zig --cache off --verbose-link --main-pkg-path . --test-filter "add backwards broadcast rank 3 to rank 4"
```

# Launch the debugger

Start your favorite debugger (gdb/lldb) pointing at the newly produced "test" binary.

```bash
lldb ./test
```