# PatchIter

The PatchIter decorator is esentially the same as the Patch decorator, but it makes the target method a generator.

If you want to yield anything from any method, use this


## Examples

```py
from Patcher import *

class TargetClass:
	def TargetMethod():
		yield "Hi2"
		
@PatchIter(TargetClass, "TargetMethod")
class Patch1:
	def prefix():
		yield "Hi"

PatchAll()

for i in TargetClass.TargetMethod():
	print(i)
'''
Output:
Hi
Hi2
'''
```