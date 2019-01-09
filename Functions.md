# Method vs. Function
* method is a built in function that depends on the type of object being applied
* Example, .upper() is a method but can also be applied as a function
* Hence, the following statement returns True
`str.upper(mystring) == mystring.upper()`

# local vs Global vs non-local
* local - object / variable created within the function is local
* Use `global x` to call object/var in the user environment.
* Use `nonlocal x` in nested functions to refer to `x` created in enclosing function.
* order is local > nonlocal > global > builtin

# Misc
* Single asterisk followed by argument name as in `*args` converts all args to a tuple accessible in the function
* Double asterisk followed by keyword argument as in `**kwargs`converts all to a dictionary accessible in the function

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
* filter uses the function like an If condition to subset the list
* need to convert map and filter objects to a list (as we did with enumerate objects)

`spells = ["protego", "accio", "expecto patronum", "legilimens"]`

`shout_spells_list = list(map(lambda item: item + '!!!', spells))`

`print(shout_spells_list)`

`['protego!!!', 'accio!!!', 'expecto patronum!!!', 'legilimens!!!']`

`filtered_list = list(filter(lambda x: len(x) > 7, spells))`

