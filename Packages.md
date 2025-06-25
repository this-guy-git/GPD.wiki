Guython Packages are small addons to Guython that can add more functions.
Packages can be created in either Guython or Python. Package commands such as 'math.cos(0.2)' are created using function definition. Ex; the package name is 'math', and a function in the package, cos(), uses Python, 'def cos(x):' and whatever value is ran through the function can be returned with 'return math.cos(x)' as it uses the Python 'math' package. A package built in Guython is used the same way, 'defexample_' and that function could be called with 'example_' as Guython packages globally define functions.

Example package in Python that says 'Hi, Mom!':
```py
def hi():
    return "Hi, Mom!"
```
Running ``example.hi()`` would return 'Hi, Mom!'.

Example package in Guython that says 'Hi, Mom!':
```gy
defhi_
.print"Hi, Mom!"
```
Running ``hi_`` would return 'Hi, Mom!'.

Since Guython functions have no operators like Python, they are more limited.