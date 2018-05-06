- Methods and variables that are not declared as static are known as instance methods and instance variables. To refer to instance methods and variables, you must instantiate the class first means you should create an object of that class first.For static you don't need to instantiate the class u can access the methods and variables with the class name using period sign which is in (.)

for example:

`Person.staticMethod();           //accessing static method.`

for non-static method you must instantiate the class.

`Person person1 = new Person();   //instantiating`

`person1.nonStaticMethod();       //accessing non-static method.`


- Static methods, variables belongs to the whole class, not just an object instance. A static method, variable is associated with the class as a whole rather than with specific instances of a class. Each object will share a common copy of the static methods, variables. There is only one copy per class, no matter how many objects are created from it.

- **Instance methods** => invoked on specific instance of a specific class. Method wants to know upon which class it was invoked. The way it happens there is a invisible parameter called 'this'. Inside of 'this' we have members of instance class already set with values. 'This' is not a variable. It's a value, you cannot change it and the value is reference to the receiver of the call. Ex: You call repairmen(instance method) to fix your TV(actual program). He comes with tools('this' parameter). He comes with specific tools needed for fixing TV and he can fix other things also.

- In **static methods** => there is no such thing as 'this'. Ex: The same repairman (static method). When you call him you have to specify which repairman to call(like electrician). And he will come and fix your TV only. But, he doesn't have tools to fix other things (there is no 'this' parameter).

- Static methods are usually useful for operations that don't require any data from an instance of the class (from 'this') and can perform their intended purpose solely using their arguments.

## Difference between Static methods and Instance methods

1. Instance method are methods which require an object of its class to be created before it can be called. Static methods are the methods in Java that can be called without creating an object of class.

2. Static method is declared with static keyword. Instance method is not with static keyword.

3. Static method means which will exist as a single copy for a class. But instance methods exist as multiple copies depending on the number of instances created for that class.

4. Static methods can be invoked by using class reference. Instance or non static methods are invoked by using object reference.

5. Static methods can’t access instance methods and instance variables directly. Instance method can access static variables and static methods directly.

6. Static methods can't be overriden as it is part of a class rather than an object. Instance methods can be overridden only if they are inherited by the subclass. A method declared final cannot be overridden. 


