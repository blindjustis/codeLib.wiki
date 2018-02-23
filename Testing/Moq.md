# Moq

basic operation:

    var mock = new Mock<x>();

where x is the type (interface of class with virtual methods) to create a Mock of.

the actual mock object is `mock.Object`

For a class with virtual methods, the virtual methods can be called by default if not mock implementation is set up>

    var mock = new Mock<x>{ CallBase = true };

Otherwise, if there is a return value, and there is no Setup, the result will be the default for the return type.

Also, the option can be set n the constructor to raise an exception if a method without a setup is called:

    var mock = new Mock<x>(MockBehavior.Strict);

##  Setups