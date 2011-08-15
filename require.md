The **require** function in an [AMD](https://github.com/amdjs/amdjs-api/wiki/AMD) implementation differs from the traditional [CommonJS require](http://wiki.commonjs.org/wiki/Modules/1.1.1#Require). There is a strong need for a callback-based require, since dynamically computed dependencies may load asynchronously.

# API Specification

## Local vs Global require <a name="localGlobal"></a>

The **local** require is the require function passed to an [AMD define factory function](https://github.com/amdjs/amdjs-api/wiki/AMD#wiki-define). Examples:

```javascript
    define(['require'], function (require) {
        //the require in here is a local require.
    });

    define(function (require, exports, module) {
        //the require in here is a local require.
    });
```

The rest of the API applies to the local require.

There MAY be a **global** require function available, and if so, it MUST support the same API as the local require.

Both local and global require  MAY support other APIs specific to the implementation.

## require(String) <a name="requireString"></a>

Synchronously returns the module export for the module ID represented by the String argument. Based on the [CommonJS Modules 1.1.1 require](http://wiki.commonjs.org/wiki/Modules/1.1.1#Require).

Example:

```javascript
    define(function (require) {
        var a = require('a');
    });
```

## require(Array, Function) <a name="requireArray"></a>

The Array is an array of String module IDs. The modules that are represented by the module IDs should be retrieved and once all the modules for those module IDs are available, the Function callback is called, passing the modules in the same order as the their IDs in the Array argument.

Example:

```javascript
    define(function (require) {
        require(['a', 'b'], function (a, b) {
            //modules a and b are not available for use.
        });
    });
```

## require.toUrl(String) <a name="toUrl"></a>

Converts a String that is of the form **[module ID] + '.extension'** to an URL path. require.toUrl resolves the module ID part of the string using its normal module ID-to-path resolution rules, except it does not resolve to a path with a ".js" extension. Then, the '.extension' part is then added to that resolved path. Example:

```javascript
    //cart.js contents:
    define (function(require) {
        //module ID part is './tmeplates/a'
        //'.extension is '.html'
        //templatePath may end up to be something like
        //'modules/cart/templates/a.html'
        var templatePath = require('./templates/a.html');

    });
```
