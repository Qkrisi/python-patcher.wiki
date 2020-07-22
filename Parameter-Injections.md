# Parameter Injections

As you may have noticed, special parameters can be passed to the patched methods

*Note*: The finalizer can only use the `__exception` parameter

These are:

### Parameter

Any `X` parameter will be the `X` parameter passed to the original method

### Result

The `__result` parameter is the value that the function will return.

### State

The `__state` parameter can be used to pass values from prefix to postfix or transpiler

### Instance

The `__instance` parameter is the instance of the class the patched method runs on (or `None` if it's static)

### Members

Any `___X` parameter (with 3 underscores) will be the `X` member of the instance (or type if it's static) the patched method runs on

### Original Method

The `__originalMethod` will be the lambda function of the original method that is patched (not the transpiler)

### Instructions (Transpiler only)

The `__instructions` will be a [Bytecode](https://docs.python.org/3/library/dis.html#dis.Bytecode) object of the original method

### Exception (Finalizer only)

The `__exception` will be the thrown exception in the other 3 methods