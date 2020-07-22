# Module Patching

You can patch methods of modules, but if another module imported it like `from <module> import <member>`, the member is in the module that imported it and not in the original. So you have to patch it there too

To patch methods in the same script as the patch that isn't contained by any class, use `__import__(__name__)` as module

# Examples

Example #1:

```py
#Main

from Patcher import *
import ModuleToPatch
import ModuleToUse

@Patch(ModuleToPatch, "TargetMethod")
class Patch1:
	def prefix(__result):
		yield SetVar("result", "This is the altered result")
		yield Stop(False)

PatchAll()

ModuleToUse.start()

#Output: This is the altered result
```

```py
#ModuleToPatch

def TargetMethod():
	return "This is the original method"
```

```py
#ModuleToUse

import ModuleToPatch

def start():
	print(ModuleToPatch.TargetMethod())
```

Example #2:

```py
#Main

from Patcher import *
import ModuleToPatch        #We don't need this here, since the ModuleToUse copied its method to itself
import ModuleToUse

@Patch(ModuleTouse, "TargetMethod")
class Patch1:
	def prefix(__result):
		yield SetVar("result", "This is the altered result")
		yield Stop(False)

PatchAll()

ModuleToUse.start()

#Output: This is the altered result
```

```py
#ModuleToPatch

def TargetMethod():
	return "This is the original method"
```

```py
#ModuleToUse

from ModuleToPatch import TargetMethod

def start():
	print(TargetMethod())
```