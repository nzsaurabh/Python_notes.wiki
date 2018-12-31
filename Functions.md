# Method vs. Function
* method is a built in function that depends on the type of object being applied
* Example, .upper() is a method but can also be applied as a function
* Hence, the following statement returns True
`str.upper(mystring) == mystring.upper()`

# Dependencies on objects and variables

Created within the function versus global. Use `global x` to call object/var in the user environment.

# Handling exceptions in functions
See code in [python_functions.py](https://github.com/nzsaurabh/Python_notes/blob/python_basics/python_functions.py)

Use try, except blocks for:
* custom error messages and 
* so that the code doesn't stop running in a loop.

We can also add else: and finally: statements to try blocks
* may use finally to let the/another script run in spite of the errors
* not so popular as just try, except

# lambda, map and filter
* one line anonymous functions - need not be available in the environment
* map applies lambda functions to all elements in a list or other object(exceptions?)
* need to convert map objects to a list (as we did with enumerate objects)
`# Create a list of strings: spells
spells = ["protego", "accio", "expecto patronum", "legilimens"]

# Use map() to apply a lambda function over spells: shout_spells
shout_spells = list(map(lambda item: item + '!!!', spells))

print(shout_spells_list)
['protego!!!', 'accio!!!', 'expecto patronum!!!', 'legilimens!!!']
`
