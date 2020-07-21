# Postfix

The postfix gets called after the original method or transpiler (unless the prefix skipped them)

It can be used to alter the result of the method, read the state from the prefix, read arguments of original method

## Examples

Alter the result of the method:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        return "This is what I return"

@Patch(TargetClass, "TargetMethod")
class Patch1:
	def postfix(__result):
		print(f"The original method returned this: {__result}")
		yield SetVar("result", "Altered it")

PatchAll()

print(f"This is what it actually returned: {TargetClass.TargetMethod()}")

'''
Output:
The original method returned this: This is what I return
This is what it actually returned: Altered it
'''
```

Read state from prefix:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():pass

@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix(__state):
		yield SetVar("state", "This is the new state")
		
	def postfix(__state):
		print(f"The prefix gave me this: {__state}")

PatchAll()

TargetClass.TargetMethod()

#Output: The prefix gave me this: This is the new state
```

Read argument of original method:

```py
from Patcher import *

class TargetClass:
    def TargetMethod(t):
        print(f"The original method got this argument: {t}")
		
@Patch(TargetClass, "TargetMethod")
class Patch1:
	def postfix(t):
		print(f"The postfix got this argument: {t}")

PatchAll()

TargetClass.TargetMethod(1)

'''
Output:
The original method got this argument: 1
The postfix got this argument: 1
'''
```