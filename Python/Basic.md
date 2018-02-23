# Basic Python

Python is normally an interpreted language. The source code can be executed line by line in a command line environment. 
It can also be executed as complete scripts. 
The command line interaction is typically used only during development, or in interactive data analysis. 

Python is an object oriented language that supports classes and inheritance.

Unlike languages typified by C and JavaScript, code blocks are not delimited by curly braces ‘{}’ but by indentation.
Typical c:

	if (a == b)
	{
		//code in if test block
		//code in if test block
	}
	//code outside of the block

In Python this would be written:

	if a == b :
		# code inside if test block
		# code inside if test block
	# code outside of the block

The block continues until the code is no longer indented by one tab.
Comments begin with a # character. Strings can be enclosed in ‘ or “
Python is a dynamically typed language. Variables have their type defined by the value last assigned to them. It is valid syntax/semantics for a variable to change its type but is considered bad practice.
Nested blocks are repeatedly indented:

	if a == b:
		for j in range(1,10):
			#code indented now 2 tabs 

Note that python supports the typical set of code constructs:

	if test:
		# code
		
	while test:
		# code
		
	for variable in iterator:
		# code
		
	with constructor as variable:	*similar to using(var variable = constructor) in c#*
		# code
		
	try:
		# code
	except exception:		*exceptions are subclasses of Exception*
		# code
	finally:				*raise is used to throw an exception*
		# code
 
### Basic Types
Python variables are references to objects and have no intrinsic type. 
The objects may be of the types like: str, int, float, bool, object, None

### Collection types
Lists and Dictionaries

	A = [’a’,’b’,’c’,’d’]
	B = { ’key0’: ’value0’, ’key1’: ’value1’ }

A is a list, B is a dictionary. Note that values can be of different types; as can the keys in the dictionary. 

Elements are accessed using [] :

	A[0] 			is ‘a’
	B[‘key0’] 		is ‘value0’
	
Element can also be sliced:

	A[1:3] 		is the list [‘b’,’c’] i.e. elements 1 and 2

Elements can be indexed in reverse order:

	A[-1] 		is ‘d’	
	
Lists and dictionaries are often manipulated using techniques from functional programming such as list comprehensions 
where a function is applied to every member of the list to create a new list.

	list = [1,2,3,4,5]
	square_list = [ x * x for x in list] 	#square_list is [1,4,9,16,25]

Collections are dynamic, and have an append method that allows items to be added to them.

### Tuples
Another type supported by Python is the Tuple ex:

	t = (’a’,’b’,’c’)
	
Tuples are immutable, you cannot change the number of elements or the values of the elements (you construct a new tuple). 
Again they types of the elements can differ.
You can use assignment to match specific fields in a tuple:

	t = (’a’, ’b’, ’c’)
	v = t[0]			v is a
	t1 = t[0:2]		t1 is (’a’,’b’)
	v1,v2,v3 = t		v1 is a, v2 is b v3 is c
	_,x,_ = t			x is b (and _ is c) 

### Function definitions
A function is declared as follows:

	def function_name(param1, param2, etc):
		#code block is indented one tab
		# code can use return to return a value

note that parameters have no declared type.

One powerful feature of python is that functions are a first class type. 
This means that functions can be assigned to variables and passed as parameters.
Example
	def add ( a, b):
		return a + b

	def process_pair (x,y,f):
		return f(x,y)

	process_pair(1,1,add) 		#is 2
	
### Names and References
Remember that the function name is just a ‘variable’
So:

	def add(a,b) :
		return a + b
	
	def sub(a,b):
		return a – b
	
	add = sub
	
	add(1,1) 		is 0 (!)

A function can be created ‘on the fly’ with the keyword lambda:

	add = lambda x,y: x + y
	add(1,1) 		#is 2

### Generator Functions
Generator functions can be used in a loop or list comprehension to act as an iterator, 
providing a series of values. The function supplies the value by using yield rather than return. 
The iterator is finished when the code returns.

	def generator():
		for i in range(1,3): 
		yield i
		
	l = [x for x in generator()]		#l has value [1,2]

### Variable Parameter Lists
Functions tha accept variable nambers of paramters are declared with the built in names *args and **kwargs. 
The first parameter type results in a list of the extra arguments, 
the second in a dictionary of name value pairs. 
(both parameters don’t have to be present and can have other normal positional parameters in front of them)

	def variadic_func(a,*args, **kwargs):
		# some code using a, args, kwargs
	
	variadic_func(0,1,2,3, x=1,y=2) 		
	
	#results in a = 0, args=[1,2,3] 
	#and kwargs = {‘x’:1, ‘y’:2}


if you wish to pass an already existing array to args prefix the argument with * , 
if you wish to pass kwargs as an already existing dictionary prefix it with **.

	L = [1,2,3]
	D = {’x’:1, ’y’:2}
	variadic_func(0, *L, **D)		#results in the same call as the previous example

Note that lists and tuples can be unwrapped into positional parameters using *

	def fun(a,b,c):
		# code using a,b,c
	
	L = [1,2,3]
	T = (1,2,3)
	
	fun(*L)		and
	fun(*T)		are valid
	
	D = {’a’:1, ’b’:2, ’c ’:’3’}
	Fun(**D)		is also valid

### Closures

Python is a block structured language, so functions can be nested in functions. Consider the following trivial example:
	def foo():
		value = 6
		def bar():
			print (value)
		return bar

It returns the function ‘bar’. Note that the name value is in scope for the function ‘bar’, but when foo returns, 
the reference is captured by bar so:

	x = foo()
	y = x()		#y has the value 6
	
### Class declarations
Classes are declared as follows:

	class classname (ParentClass):
		def __init__(self, other parameters ):
			#implementation
			# use self.variable name to cate instance variables
	
		def methodname(self, other parameters):
			#implementation
			# use self.variablename and self.methodname
			# to refer to instance variables and methods

Where parent class is the class it inherits from, top level classes will inherit from object. 
The method called __init__ (note there are two (2) underscored before and after the init) 
is a special method name that is used as a constructor. 
The first parameter of any instance variable or method is a reference to the current instance, by convention it is named self. 
All calls to other methods use the ‘self.’ prefix. 

Class members do not have the ‘self’ parameter and are decorated @staticmethod

#### Constructors
Instances are created by calling the class name with the parameters expected by the __init__ method (apart from self of course).
Example

	class TestFramework(object):
		"""Selenium Web driver based web test support.
		Allows the use of template and data files in test cases"""
	
		def __init__(self, base_url, test_repo, driver):
			self.baseUrl = base_url
			self.repo = Repo(test_repo)
			self.browser = driver

in this case the class constructor takes 3 parameters: base_url, test_repo and drive.
You would create an instance of TestFramework like this:

	url = ‘some url’
	repo = ‘some path’
	browser = get_browser()  # say
	session = TestFramework(url,repo,browser)

#### Class Values and methods
Attributes that have a value common to all instances of a class can be declared:

	class some_class(object):
		x = 0
		
All instances of some_class have an attribute some_class.x with a shared value (initially 0) 

#### Constructor Inheritance
An important difference when comparing Python classes to say C# is that the __init__ method is inherited if not overwritten.
	class A (object):
		def __init__(self):
			self.value = 6
	
	class B(A):
		def __init__(self):
			delf.value = 5
			
	class C(A): pass  # pass does nothing
	
	a = A()
	b = B()
	c = C()
	print(a.value,b.value,c.value) 		is 6,5,6 

Perhaps more importantly:	

	class D(A):
		def __init__(self):
			pass
	
	d = D()
	print(d.value) 		#is an error (!)

Typically if you must override the constructor you must call the constructor for the superclass:

	class D(A):
		def __init__(self):
			super().__init__()

	d = D()
	print(d.value) 		#is now 6

Finally, Python does not really support interfaces, it uses duck typing so:

	class A (object) :
		def get_value(self):
			return ‘A’
	
	class B(object):
		def get_value(self):
			return ‘B’ 
	
	def PrintInstance(instance):
		value = instance.get_value()
		print(value)
	
	a = A()
	b = B()
	
	PrintInstance(a)
	PrintInstance(b)		#prints A \n B
 
### Decorators
Methods on classes and functions in Python can have their behaviour modified by Decorators. 
Decorators have a similar role to attributes in .Net. 
(Note, in python the term ‘attribute’ refers to a property of a class)
The syntax for a decorator is:

	@DecoratorName
	def foo(params):
		#some code

Where the decorator is called DecoratorName.
A Decorator is just a function that takes the previous function as a parameter and modifies it’s behaviour:

	def DecoratorName(function, params)
		#do some stuff
		Function(params)
		#do some other stuff

Where this is most useful is in class definitions. The returned value of the decorator is used as the implementation of the method it marks, typically being used for interception to implement cross cutting concerns:

	def bar(func):
		def inner(self):
			print('before')
			func(self)
			print('after')
		return inner

	class DecMeth(object):
	
		@bar
		def Meth(self):
			print('In')

	v = DecMeth()
	v.Meth()		#Will print ‘before’\n’In’\n’after’\n

### Functional Programming
The module functools has a function partial that allows functions to be constructed by currying values:

	using functools import partial
	def div(a,b) : return b/a
	div_two = partial(div,2)
	div_two(4)		has value 2 note that it is a that has been curryed

Modules
Python programs are constructed as a set of modules. 
A module is a python file that can contain functions, class definitions and other code.

Code in another file or at the console command line makes use of the code defined in other modules using the import command. 
The module_name is the filename without the .py:

	from module_name import def1, def2, etc.
	from module_name import *
	
or just 
	
	import module_name 

the first version allows the imported functions to be used directly:

file : mod.py

	def add(a,b):
		return a + b
	
	def sub(a,b):
		return a – b
	
	def mul(a,b):
		return a * b


file : top_level.py

	from mod import add, sub
	b = add(1,1) 		# only add and sub are available

The second form would import all the definitions, because it may import name clashes it is not commonly used 

file : top_level.py

	from mod import *
	b = add(1,1) 		# mul, add and sub are available

The third version imports all the definition in mod.py but usage requires the module name used a prefix:

file : top_level.py

	import mod
	b = mod.add(1,1) 	# mul, add and sub are available but require prefix mod.

A proper module is a directory containing python scripts on the python search path. 
A directory requires a file called __init__.py to be considered (the file can be empty). 
Such trees are referenced using directory.filename for the module name. 
 
