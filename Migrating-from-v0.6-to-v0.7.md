Did we miss any features you like? Did we skip over any breaking changes you found? Feel free to document them below.

## Breaking changes

 - We've **dropped official `v0.10` support**. It should still work for now, but we'll only be fixing easy fixes for bugs on that platform. Some new features are not available on `v0.10`.
 - Commands now return string-like objects, instead of vanilla JS strings. This is so that we could easily add methods without extending `String.prototype`. If you need to pass the output of a ShellJS command to a non-ShellJS function, use `.toString()`. Ex. `if(fs.existsSync(which('git').toString())) { ... }`
 - Regular strings don't have the `.to()` and `.toEnd()` methods anymore. To work around this, convert them with the [ShellString function](https://github.com/shelljs/shelljs#shellstringstr): `ShellString('this is a regular string').to('file1.txt')`. Using strings currently still works for `require('shelljs/global')`, but this is deprecated, and we suggest you switch to using `ShellStrings` instead.
 - `cp()` has changed slightly when handling directories. It used to copy all the contents of a directory (not the directory itself), but now it copies the directory too. So `cp('src/', 'dest/')` creates `dest/src/`. If you need the old behavior back, try `cp('src/*', 'dest/')`. This was done to be more consistent with Unix.
 - `exec()` used to return an object with the `.output` attribute. `exec()` now returns a ShellString, so `.output` has been permanently replaced with `.stdout`.
 - `shell.exec(cmd).stdout.to('file.txt')` used to work. Now you should use `shell.exec(cmd).to('file.txt')` instead.

## Awesome features

 - **Support for pipes!** Try out `grep('foo', 'file1.txt').sed(/o/g, 'a').to('file2.txt')`
 - Globbing available on all commands!
 - Glob behavior is more consistent with Bash, now that we've switched the [glob module](https://github.com/isaacs/node-glob)
 - All commands output objects with `.stdout`, `.stderr`, & `.code` attributes (just like `exec()`, so checking error messages and return codes is easier than ever. Checkout what `echo(cd('fake directory').stderr, ls('fake file').code)` shows.
 - `exec()` works, even if you have a space in your username
 - More consistent handling of symlinks, along with the `-L` and `-P` flags for `cp()`.