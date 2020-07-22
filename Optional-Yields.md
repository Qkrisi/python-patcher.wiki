# Optional Yields

There are classes that can be yielded by the methods:

| Name | Can be used by... |
| --- | --- |
| Stop | Prefix |
| SetVar | Prefix, Transpiler, Postfix |

## Stop

The stop can be used by the prefix to stop the process and skip the original method (the postfix will run)

Arguments:

| Name | Type | Default value | Description |
| --- | --- | --- | ---|
| state | `bool` | - | If false, the original method / transpiler will be skipped
| _yield | `bool` | False | If true, this Stop instance will be yielded too with PatchIter |

## SetVar

The SetVar can be used to change the value of any parameter at the source (The parameter already in the method won't change)

This can be used to alter arguments of methods, change members of the target class / module, alter result or state

Arguments:

| Name | Type | Default value | Description |
| --- | --- | --- | --- |
| name | `str` | - | The name of the parameter to change (The 2 or 3 underscores at the start is optional) |
| value | `object` | - | The value to change the parameter to |
| _yield | `bool` | False | If true, this SetVar instance will be yielded too with PatchIter |

## Examples

Stop #1:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("I'm not called")
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix():
		print("I'm called")
		yield Stop(False)
		print("I'm not called")
	
	def postfix():
		print("I'm called again")

PatchAll()

TargetClass.TargetMethod()

'''
Output:
I'm called
I'm called again
'''

```

Stop #2:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("I'm called #2")
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix():
		print("I'm called #1")
		yield Stop(True)
		print("I'm not called")

PatchAll()

TargetClass.TargetMethod()

'''
Output:
I'm called #1
I'm called #2
'''
```

SetVar #1:

```py
from Patcher import *

class TargetClass:
	def __init__(self, t):
		self.T = t
		
	def TargetMethod(self):
		print(self.T)
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix(___T):
		print(f"Prefix got this text: {___T}")
		yield SetVar("___T", "Altered")

PatchAll()

TargetClass("Original").TargetMethod()

'''
Output:
Prefix got this text: Original
Altered
'''
```

SetVar #2:

```py
from Patcher import *

class TargetClass:
	def TargetMethod(t):
		print(t)
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix(t):
		print(f"Prefix got this text: {t}")
		yield SetVar("t", "Altered")

PatchAll()

TargetClass.TargetMethod("original")

'''
Output:
Prefix got this text: original
Altered
'''
```