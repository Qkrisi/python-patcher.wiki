# Safe Patching

Methods that are imported from modules, but need an object reference, but you use it statically have to be passed an object reference after patching it

In this example I'll use `random.randint`

The `random.randint` method is a classmethod of `random.Random` ([source](https://github.com/python/cpython/blob/master/Lib/random.py#L334)) but can be ran without a reference, like `random.randint(1, 2)`

But after patching it, it needs a reference as it's a classmethod: `random.randint(self, a, b)`

This can be done by just placing a `None` in place of the `self` argument: `random.randint(None, 1, 2)`

But if the `force` parameter of the Patch decorator is true, it tries to detect these cases and pass a `None` as instance automatically. But it may fail if a reference is passed but another parameter is missing.

## Examples

Without force:

```py
from Patcher import *
import random

@Patch(random, "randint")
class Patch1:
	def prefix(__result):
		yield SetVar("result", random.random())
		yield Stop(False)
		
PatchAll()

print(random.randint(None, 1, 2))

#Output: *A random float between 0 and 1*
```

With force:

```py
from Patcher import *
import random

@Patch(random, "randint", True)
class Patch1:
	def prefix(__result):
		yield SetVar("result", random.random())
		yield Stop(False)
		
PatchAll()

print(random.randint(1, 2))

#Output: *A random float between 0 and 1*
```