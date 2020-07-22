# Prefix

The prefix gets called before the original method

It can be used to edit arguments of the original method, skip the original method, pass values to the postfix, etc.

For more info about `Stop` and `SetVar`, look at the [Yieldables](https://github.com/Qkrisi/python-patcher/wiki/Optional-Yields) page

## Examples

Basic:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("This is called 2nd")

@Patch(TargetClass, "TargetMethod")
class Patch1:
    def prefix():
        print("This is called 1st")

PatchAll()

TargetClass.TargetMethod()

'''
Output:
This is called 1st
This is called 2nd
'''
```

Skip original method:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("This won't get printed")

@Patch(TargetClass, "TargetMethod")
class Patch1:
    def prefix():
        print("This will get printed")
        yield Stop(False)

PatchAll()

TargetClass.TargetMethod()

#Output: This will get printed
```

Modifying arguments:

```py
from Patcher import *

class TargetClass:
    def TargetMethod(t):
        print(f"The original method received this text: {t}")

@Patch(TargetClass, "TargetMethod")
class Patch1:
    def prefix(t):
        print(f"The prefix received this text: {t}")
        yield SetVar("t", "I'm a modified text")

PatchAll()

TargetClass.TargetMethod("I'm the original text")

'''
Output:
The prefix received this text: I'm the original text
The original method received this text: I'm a modified text
'''
```

Pass value to postfix:

```py
from Patcher import *

class TargetClass:
    def TargetMethod():
        print("Original method called")

@Patch(TargetClass, "TargetMethod")
class Patch1:
	def prefix(__state):
		print("Prefix called")
		yield SetVar("state", "This is a value")
	
	def postfix(__state):
		print(f"Postfix called with this state: {__state}")

PatchAll()

TargetClass.TargetMethod()

'''
Output:
Prefix called
Original method called
Postfix called with this state: This is a value
'''
```