> ⚠️ **Warning:** Electron is not officially supported. I will accept contributions for electron support provided that they do not negatively impact usage of the project under NodeJS.

Known issues:

 - `rm` has issues deleting ASAR archives (See [#618](https://github.com/shelljs/shelljs/issues/618), [#628](https://github.com/shelljs/shelljs/pull/628))
   - **Known workaround:** set `process.noAsar = true` before using `shell.rm()`
 - `exec` is currently broken (See [#480](https://github.com/shelljs/shelljs/issues/480))
   - **Known workaround:** set `config.execPath` to the absolute path of your Node binary. You can usually run `which node` or `which nodejs` in your terminal to find this. You _may_ have success using `shell.config.execPath = shell.which('node').toString()`, but this is **not guaranteed** to work! See [#704](https://github.com/shelljs/shelljs/issues/704) for more discussion.
 - Anything with the [Electron](https://github.com/shelljs/shelljs/issues?q=sort%3Aupdated-desc%20state%3Aopen%20label%3Aelectron) tag.

If you find any issues with electron support, please file a Github issue and I'll triage it. If you think these workarounds are insufficient, please comment on those issues.