# print
change end of line using kwarg end = ''

`mystring= 'happy new year' `

`for c in mystring: print(c, end = ' ')`

# enumerate
* To return the iteration number in python loops. 
* use `list()` to capture the output in a list where 0 element is iteration number or index

# for loops
* numpy arrays: `np.nditer(x)`
* dictionaries: `key, value in x.items()`
* pandas data frame: `rowlabel, rowseries in x.iterrows()`

# convert string to object, function or method name
`type(eval('tuple'))`