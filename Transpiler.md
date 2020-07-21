# Transpiler

If present, the transpiler gets called instead of the original method

*Note*: You can still access the original method by the `__originalMethod` injection

The transpiler can access an exclusive injection called `__instructions` which returns a [Bytecode](https://docs.python.org/3/library/dis.html#dis.Bytecode) object of the original method

## Examples

Read instructions:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("I didn't get called")

@Patch(TargetClass, "TargetMethod")
class Patch1:
	def transpiler(__instructions):
		print("I got called")
		for inst in __instructions:
			print(inst.opname)

PatchAll()

TargetClass.TargetMethod()

'''
Output:
I got called
LOAD_GLOBAL
LOAD_CONST
CALL_FUNCTION
POP_TOP
LOAD_CONST
RETURN_VALUE
'''
```