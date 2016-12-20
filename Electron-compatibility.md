We currently do not support compatibility with running ShellJS within electron, but are planning to begin work for this.

Known issues:

 - `rm` has issues deleting ASAR archives (See [#618](https://github.com/shelljs/shelljs/issues/618), [#628](https://github.com/shelljs/shelljs/pull/628))
   - **Known workaround:** set `process.noAsar = true` before using `shell.rm()`
 - `exec` is currently broken (See [#480](https://github.com/shelljs/shelljs/issues/480))
   - No known workaround yet. This is due to the fact that electron changes `process.execPath` to point somewhere unexpected

If you find any issues with electron support, please file a Github issue and we'll look at it promptly.