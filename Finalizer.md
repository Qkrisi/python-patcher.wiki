# Finalizer

The finalizer gets called when an exception occurs in the prefix, original method, transpiler or postfix.

It also has an exclusive injection: `__exception` which is the caught exception

If it returns an exception, it gets thrown

It can be used to suppress exceptions, remap exceptions

## Examples

Suppress exceptions:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        int("This is not a number")
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def finalizer(__exception):
		print(f"Caught this exception: {str(__exception)}")

PatchAll()

TargetClass.TargetMethod()

#Output: Caught this exception: invalid literal for int() with base 10: 'This is not a number'
```

Remap exceptions:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        int("This is not a number")
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def finalizer(__exception):
		return NameError(f"Please fix code, I got this error: {str(__exception)}")

PatchAll()

TargetClass.TargetMethod()

#Raised error: NameError: Please fix code, I got this error: invalid literal for int() with base 10: 'This is not a number'
```