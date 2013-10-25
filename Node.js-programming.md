# Avoid to crush node runtime by calling a constructor of native object without `new`

As as module exports, to provide a wrapped JS function to call the constructor with `new`. e.g.

```js
var nativemod = require("build/Release/mynativemod");

exports.Ctor = function () {
   return new nativemod.Ctor();
};
```

# Generic constructor wrapper by `bind` with `new`

If usual functions, you can use `apply` or `call` and `arguments` for forwarding wrapped functions.

For wrapping constructors, combine with ECMAScript5 `bind` as:

```js
var WrapperCtor = function Ctor() {
    var args = [null].concat([].slice.call(arguments));
    var ctor = RawCtor.bind.apply(raw.Camera, args);
    return new ctor;
};
```


