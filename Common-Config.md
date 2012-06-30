## DRAFT, Not completed yet

An AMD loader is not **required** to implement all of these configuration values, but if it does provide a capability that is satisfied by these configuration values, it should use these configuration names, structures and behavior.

## baseUrl

String: Indicates the root used for ID-to-path resolutions. Relative paths are
relative to the current working directory. In web browsers, the current working
directory is the directory containing the web page running the script.

Example:

```javascript
{
    baseUrl: './foo/bar'
}
```

## paths

Object. A property in the object is an absolute module ID prefix, and the value
can either be a String or Object that indicates properties to give to module IDs
that start with the ID prefix.

Values can be either:

* String: a path value to use for the module ID prefix.  If it is a relative path, it it relative to baseUrl. It can be an absolute path, like `/top/level/dir` or ``//top/level/dir` or `http://some.domain.com/top/level/dir`.
* Object: an object that can have the following properties:
    * **location**: String. Optional. a path value to use for the module ID prefix. Behaves the same as if a String is used for that paths value.
    * **map**: Object. Optional. See [details under the [map](#map) section.

## packages

Array of package configuration (packageConfig) objects. Package configuration
is for traditional CommonJS packages, which has different path lookup rules
than the default ID-to-path lookup rules used by a loader.

**Default lookup rules** are ,`baseUrl +
'module/id' + .js`, where **paths** config can be used to map part of
`'module/id'` to another path.

**Package lookup rules** use a special lookup rule when 'packageName' is used.
For the "main module" of a package, instead of it being
`baseUrl + 'packageName' + '.js'`, it is:

    baseUrl + (packageConfig.location || 'packageName') + '/' + (packageConfig.main || 'main') + '.js'

For 'packageName/otherId', the rule is similar to paths, but packageConfig is
used instead:

    baseUrl + (packageConfig.location || 'packageName') + '/' + 'otherId' + '.js'

The package configuration object can either be:

* String: The first segment of an absolute module ID, which indicates the package name. So, for a module ID of `some/thing/here`, the first segment of the module ID is `some`. In that example `some` is the package name, and the value used for this config value.
* Object: a configuration object that can have the following properties:
    * **name**: String. first segment of an absolute module ID (see String section immediately above).
    * **location**: String. Optional.
    * **main**: The module ID to use inside the package for the "main module".
    * **map**: Object. Optional. See [details under the [map](#map) section.

    packages: [
        {
            name: 'dojo',
            location: 'dojo/1.7.1',
            main:'main'
        }
    ]

## map <a name="map"></a>

Object. Specifies for a given module ID prefix, what module ID to use in place of another module ID. For example, how to express "when 'bar' asks for module ID 'foo', actually use module ID 'foo1.2'".

This sort of capability is really important for larger projects which may have two sets of modules that need to use two different versions of 'foo', but they still need to cooperate with each other. 

This is different from `paths` config. `paths` is only for setting up root paths for module IDs, not for mapping one module ID to another one.

```javascript
{
    map: {
        'some/newmodule': {
            'foo': 'foo1.2'
        },
        'some/oldmodule': {
            'foo': 'foo1.0'
        }
    }
}
```

If the modules are laid out on disk like this:

* foo1.0.js
* foo1.2.js
* some/
    * newmodule.js
    * oldmodule.js

When 'some/newmodule' does `require('foo')` it will get the foo1.2.js file, and when 'some/oldmodule' does `require('foo')` it will get the foo1.0.js file.

This feature only works well for scripts that are real AMD modules that call define() and register as anonymous modules. If named modules are being used, it will not work.

There is a "*" map value which means "for all modules loaded, use this map config". If there is a more specific map config, that one will take precedence over the star config. 

Example:

```javascript
{
    map: {
        '*': {
            'foo': 'foo1.2'
        },
        'some/oldmodule': {
            'foo': 'foo1.0'
        }
    }
}
```

In this example if 'some/oldmodule' asks for 'foo', it will get 'foo1.0', where if any other module who asks for 'foo' will get 'foo1.2'.

## config

A configuration object available to modules that match the absolute module ID listed in the config object. Modules with a matching module ID can access the configuration object via `module.config`, which is an Object value. The Object value is mutable.

Example:

```javascript
{
    config: {
        'some/module/id': {
            limit: 40
        }
    }
}
```

For the module that resolves to the absolute module ID of 'some/module/id', `module.config.limit === 40`
