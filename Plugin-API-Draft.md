# Plugins

ShellJS v1.0.0 will contain a plugin API. This is the current working version of that API.

```javascript

/**
 * We're going to create shelljs-plugin-foo.
 *
 * shelljs-plugin-foo will expose three methods:
 * - shell.foo(['-q',] str): return a ShellString: "foo: <str>!". Don't append a '!' if -q is passed.
 * - shell.foo.bar.baz(num): Print: "foo bar baz x<num>". Return <num> times 3.
 *
 * Notice how you can't call shell.foo.bar(). It's not a function.
 */

// node_modules/shelljs-plugin-foo/index.js (plugin implimentation)

// Notice how we don't require shelljs directly (it's a peerDependency)
export default function ($, utils) {
  // First, define our commands
  const $foo = ({ quiet }, str) => `foo: ${str}${quiet ? '!' : ''}`;
  const $fooBarBaz = num => {
     $.echo(`foo bar baz x${num}`); // Access to $ thanks to closures.
     return num * 3;
  }

  // Now put them on to $. We can't just use assignment:
  // $.foo = foo; // NO!
  // We use utils.plugin:
  const foo = utils.plugin(
                            $, // Target to put the command on.
                            'foo', // Name of command
                            foo, // Actual command (this gets wrapped automagically)
                            { 'q': 'quiet' } // You get parseOptions for free!
                          );
  const foo_bar = utils.plugin(foo, 'bar'); // Non-callable command.
  const foo_bar_baz = utils.plugin(
                            foo_bar, // Target to put the command on.
                            'baz', // Name of command
                            $fooBarBaz, // Actual command (this gets wrapped automagically)
                            false, // Disable option parsing
                            { retShellString: false } // `wrap` options. In this case, we don't want to ShellStringify our return value.
                          );
};


// In index.js (consumer of plugin)
var $ = require('shelljs'); // No ideas yet for global mode.

$.use(require('shelljs-plugin-foo'));

$.foo('Plugins'); // 'foo: Plugins!'
$.foo('-q', 'testing, 1, 2, 3.'); // 'foo: testing, 1, 2, 3'
$.foo.bar.baz(10); // Logs: 'foo bar baz x10', Returns 30.

$.foo.bar(); // TypeError
```

This also makes dependencies easy:

```javascript
// node_modules/shelljs-plugin-git-lfs/index.js

export default function ($, utils) {
    $.use(require('shelljs-plugin-git')); // Our dependency. It's smart enough to only `use` it once.
    utils.plugin($.git, 'lfs', $gitLfs, ...);
    // ...
};

// index.js
$.use(require('shelljs-plugin-git-lfs'));

$.git.lfs(...);
```

And `utils` has a bunch of other useful functions and polyfills. (It's the successor to `common.js`).