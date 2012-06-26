<!--
修改本文档请以注释的方式保留原文，以便其它翻译者指正以及对本文档更新。 
-->
<!--
The Asynchronous Module Definition (**AMD**) API specifies a mechanism for defining modules such that the module and its dependencies can be asynchronously loaded. This is particularly well suited for the browser environment where synchronous loading of modules incurs performance, usability, debugging, and cross-domain access problems.
-->
异步模块定义（AMD）的编程接口提供了定义模块，及异步加载该模块的依赖的机制。它非常适合于使用于浏览器环境，浏览器的同步加载模块机制会带来性能，可用性，调试和跨域访问的问题。

<!--
* [Tests](https://github.com/amdjs/amdjs-tests)
* [Discussion](https://groups.google.com/group/amd-implement)
-->

* [测试](https://github.com/amdjs/amdjs-tests)
* [讨论](https://groups.google.com/group/amd-implement)

<!--
# API Specification
-->

# API 说明

<!--
## define() function <a name="define"></a>
-->

## define() 函数<a name="define"></a>

<!--
The specification defines a single function "define" that is available as a free variable or a global variable. The signature of the function:

```javascript
    define(id?, dependencies?, factory);
```
-->

本规范只定义了一个函数 "define"，它是全局变量。函数的描述为：

```javascript
    define(id?, dependencies?, factory);
```

<!--
### id <a name="define-id"></a>
-->

### 名字 <a name="define-id"></a>

<!--
The first argument, id, is a string literal. It specifies the id of the module being defined. This argument is optional, and if it is not present, the module id should default to the id of the module that the loader was requesting for the given response script. When present, the module id MUST be a "top-level" or absolute id (relative ids are not allowed).
-->
第一个参数，id，是个字符串，它指的是定义中模块的名字，这个参数是可选的。如果没有提供该参数，模块的名字应该默认为模块加载器请求的指定脚本的名字。如果提供了该参数，模块名**必须**是“顶级”的和绝对的（不允许相对名字）。

<!--
#### module id format <a name="define-id-notes"></a>
-->

#### 模块名的格式 <a name="define-id-notes"></a>

<!--
Module ids can be used to identify the module being defined, and they are also used in the dependency array argument. Module ids in AMD are a superset of what is allowed in [CommonJS Module Identifiers](http://wiki.commonjs.org/wiki/Modules/1.1.1#Module_Identifiers). Quoting from that page:

* A module identifier is a String of "terms" delimited by forward slashes.
* A term must be a camelCase identifier, ".", or "..".
* Module identifiers may not have file-name extensions like ".js".
* Module identifiers may be "relative" or "top-level". A module identifier is "relative" if the first term is "." or "..".
* Top-level identifiers are resolved off the conceptual module name space root.
* Relative identifiers are resolved relative to the identifier of the module in which "require" is written and called.
-->

模块名用来唯一标识定义中模块，它们同样在依赖性数组中使用。AMD的模块名规范是是[CommonJS模块名规范](http://wiki.commonjs.org/wiki/Modules/1.1.1#Module_Identifiers)的超集。引用如下：

* 模块名是用正斜杠分割的有意义单词的字符串
* 单词须为驼峰形式，或者"."，".."
* 模块名不允许文件扩展名的形式，如“.js”
* 模块名可以为 "相对的" 或 "顶级的"。如果首字符为“.”或“..”则为相对的模块名
* 顶级的模块名从根命名空间的概念模块解析
* 相对的模块名从 "require" 书写和调用的模块解析

<!--
The CommonJS module id properties quoted above are normally used for JavaScript modules.
-->
CommonJS模块id属性常被用来JavaScript模块。

<!--
If [[Loader-Plugins]] are supported in the AMD implementation, then "!" is used to separate the loader plugin's module id from the plugin's resource id. Since plugin resource ids can be extremely free-form, most characters should be allowed for plugin resource ids.
-->
如果[[Loader-Plugins]] 被AMD规范的实现所支持，那么 “!” 用来分开加载器插件的模块名和插件的资源名。因为插件的资源名是非常自由的，资源名应该允许大多的字符。

<!--
### dependencies <a name="define-dependencies"></a>
-->
### 依赖 <a name="define-dependencies"></a>

<!--
The second argument, dependencies, is an array literal of the module ids that are dependencies required by the module that is being defined. The dependencies must be resolved prior to the execution of the module factory function, and the resolved values should be passed as arguments to the factory function with argument positions corresponding to indexes in the dependencies array. 
-->
第二个参数，dependencies，是个定义中模块所依赖模块的数组。依赖模块必须根据模块的工厂方法优先级执行，并且执行的结果应该按照依赖数组中的位置顺序以参数的形式传入（定义中模块的）工厂方法中。

<!--
The dependencies ids may be relative ids, and should be resolved relative to the module being defined. In other words, relative ids are resolved relative to the module's id, and not the path used to find the module's id.
-->
依赖的模块名如果是相对的，应该解析为相对定义中模块。换句话来说，相对名解析为相对与模块的名字，并非相对于寻找该模块的名字的路径。

<!--
This specification defines three special dependency names that have a distinct resolution. If the value of "require", "exports", or "module" appear in the dependency list, the argument should be resolved to the corresponding free variable as defined by the CommonJS modules specification. 
-->
本规范定义了截然不同的三种特殊的依赖关键字。如果"require","exports", 或 "module"出现在依赖列表中，参数应该按照CommonJS模块规范自由变量去解析。

<!--
The dependencies argument is optional. If omitted, it should default to ["require", "exports", "module"]. However, if the factory function's arity (length property) is less than 3, then the loader may choose to only call the factory with the number of arguments corresponding to the function's arity or length.
-->
依赖参数是可选的，如果忽略此参数，它应该默认为["require", "exports", "module"]。然而，如果工厂方法的长度属性小于3，加载器会选择以函数的长度属性指定的参数个数调用工厂方法。

<!--
### factory <a name="define-factory"></a>
-->
### 工厂方法 <a name="define-factory"></a>

<!--
The third argument, factory, is a function that should be executed to instantiate the module or an object. If the factory is a function it should only be executed once. If the factory argument is an object, that object should be assigned as the exported value of the module.
-->
第三个参数，factory，为模块初始化要执行的函数或对象。如果为函数，它应该只被执行一次。如果是对象，此对象应该为模块的输出值。

<!--
If the factory function returns a value (an object, function, or any value that coerces to true), then that value should be assigned as the exported value for the module.
-->
如果工厂方法返回一个值（对象，函数，或任意强制类型转换为true的值），应该为设置为模块的输出值。

<!--
#### Simplified CommonJS wrapping <a name="commonjs-wrap"></a>
-->
#### 简单的 CommonJS 转换 <a name="commonjs-wrap"></a>

<!--
If the dependencies argument is omitted, the module loader MAY choose to scan the factory function for dependencies in the form of require statements (literally in the form of require("module-id")). The first argument must literally be named require for this to work. 
-->
如果依赖性参数被忽略，模块加载器**可以**选择扫描工厂方法中的require语句以获得依赖性（字面量形为require("module-id")）。第一个参数必须字面量为require从而使此机制正常工作。

<!--
In some situations module loaders may choose not to scan for dependencies due to code size limitations or lack of toString support on functions (Opera Mobile is known to lack toString support for functions). 
-->
在某些情况下，因为脚本大小的限制或函数不支持toString方法（Opera Mobile是已知的不支持函数的toString方法），模块加载器可以选择扫描不扫描依赖性。

<!--
If the dependencies argument is present, the module loader SHOULD NOT scan for dependencies within the factory function.
-->
如果有依赖参数，模块加载器**不应该**在工厂方法中扫描依赖性。

<!--
## define.amd property <a name="defineAmd"></a>
-->
## define.amd 属性 <a name="defineAmd"></a>

To allow a clear indicator that a global define function (as needed for script src browser loading) conforms to the AMD API, any global define function SHOULD have a property called "amd" whose value is an object. This helps avoid conflict with any other existing JavaScript code that could have defined a define() function that does not conform to the AMD API.

The properties inside the define.amd object are not specified at this time. It can be used by implementers who want to inform of other capabilities beyond the basic API that the implementation supports. 

Existence of the define.amd property with an object value indicates conformance with this API. If there is another version of the API, it will likely define another property, like define.amd2, to indicate implementations that conform to that version of the API.

An example of how it may be defined for an implementation that allows loading more than one version of a module in an environment:

```javascript
    define.amd = {
      multiversion: true
    };
```
The minimum definition:

```javascript
    define.amd = {};
```

## Transporting more than one module at a time <a name="transporting"></a>

Multiple define calls can be made within a single script. The order of the define calls SHOULD NOT be significant. Earlier module definitions may specify dependencies that are defined later in the same script. It is the responsibility of the module loader to defer loading unresolved dependencies until the entire script is loaded to prevent unnecessary requests.

# Examples <a name="examples"></a>

## Using require and exports

Sets up the module with ID of "alpha", that uses require, exports and the module with ID of "beta":

```javascript
   define("alpha", ["require", "exports", "beta"], function (require, exports, beta) {
       exports.verb = function() {
           return beta.verb();
           //Or:
           return require("beta").verb();
       }
   });
```

An anonymous module that returns an object literal:

```javascript
   define(["alpha"], function (alpha) {
       return {
         verb: function(){
           return alpha.verb() + 2;
         }
       };
   });
```

A dependency-free module can define a direct object literal:

```javascript
   define({
     add: function(x, y){
       return x + y;
     }
   });
```

A module defined using the simplified CommonJS wrapping:

```javascript
   define(function (require, exports, module) {
     var a = require('a'),
         b = require('b');

     exports.action = function () {};
   });
```

# Global Variables <a name="global"></a>

This specification reserves the global variable "define" for use in implementing this specification, the package metadata asynchronous definition API and is reserved for other future CommonJS APIs. Module loaders SHOULD not add additional methods or properties to this function.

This specification reserves the global variable "require" for use by module loaders. Module loaders are free to use this global variable as they see fit. They may use the variable and add any properties or functions to it as desired for module loader specific functionality. They can also choose not to use "require" as well.

# Usage notes <a name="usage"></a>

It is recommended that define calls be in the literal form of 'define(...)' in order to work properly with static analysis tools (like build tools).

# Relation to CommonJS <a name="commonjs-relation"></a>

A version of this API started on the CommonJS wiki as a transport format, as Modules Transport/C, but it changed over time to also include a module definition API. Consensus was not reached on the CommonJS list about recommending this API as a module definition API. The API was transferred over to its own wiki and discussion group.

AMD can be used as a transport format for CommonJS modules as long as the CommonJS module does not use computed, synchronous require('') calls. CommonJS code that use computed synchronous require('') code can be converted to use the callback-style [[require]] supported in most AMD loaders.