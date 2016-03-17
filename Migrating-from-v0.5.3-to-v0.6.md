## Breaking changes

 - The semantics of `ln('-s', ...)` changed slightly. Relative symbolic links are now relative *to the destination*, not to the source like they were in v0.5.3. This is consistent with Unix. If you notice that your links break, you may be able to use absolute symbolic links instead using `path.resolve()`.
 - `mv()` and `cp()` now use the `-f` flag by default. This is also to be more consistent with Unix. Previously, `mv(srcFile, destFile)` would complain if `destFile` already existed. If you need the old behavior back, use the `-n` (no-clobber) option.

## Awesome features

 - This actually runs on Windows! We added Appveyor CI for `v0.6`, and got many of our functions fixed to be Windows compatible (special thanks to @BYK).
 - You can use `~/` to specify your home directory!
 - `ls('-l')` and `ls('-d')` are now available.
 - **new command**: `touch()` - create files, modify timestamps, etc.
 - **new command**: `set()` - edit configuration variables easily (try out `set('-e')`)