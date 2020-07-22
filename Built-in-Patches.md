# Built-in Patches

Patching methods of Built-in classes is supported, but it needs [Forbiddenfruit](https://pypi.org/project/forbiddenfruit/) to be installed.

# Examples

```py
from Patcher import *
import random

@Patch(str, "upper")
class Patch1:
	def prefix(__result, __instance):
		yield SetVar("result", __instance.lower())
		yield Stop(False)
		
PatchAll()

print("This Is a MeSsEd UP sTrIng".upper())

#Output: this is a messed up string
```