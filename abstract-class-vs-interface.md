# Interface
- An interface is a programming structure/syntax that allows the computer to enforce certain properties on an object (class). For example, say we have a car class and a scooter class and a truck class. Each of these three classes should have a start_engine() action. How the "engine is started" for each vehicle is left to each particular class, but the fact that they must have a start_engine action is the domain of the interface.

- An interface has a very simple syntax that looks very much like a class definition... public interface XYZZY. Inside the {} of the interface is a list of functions that must be found in any object that purports to "follow" the interface.

- Interfaces are placed in their own files which have the same name as the interface (are Capitalized) and end with the familiar language extension (e.g., ".as"). The following interface would be placed in a "Vehicle.as" file.

### Below are enumerated the differences between an interface and a class.

1. No VARIABLES are allowed to be declared by the interface.

2. An interface is about actions that are allowed, not about data or implementation of those actions.

3. The keyword public is not placed in front of the function prototypes. By definition, all functions listed in an interface must be public functions.

4. There is no code after the function prototype. The normal {} are replaced with a single semi-colon.

An **interface** is like a "purely" **abstract class**. **The class and all of its methods are abstract**. An abstract class can have implemented methods but the class itself cannot be instantiated (useful for inheritance and following DRY).

For an interface, since there isn't any implementation at all they are useful for their purpose: a contract. If you implement the Interface then you must  implement the methods in the interface.

So the difference is an abstract class can have implemented methods whereas a interface cannot.

The reason they are separate is so a class can implement several interfaces. Java and C# restrict a class to inherent from a single parent class. Some languages allow you to inherit from multiple classes and you could accomplish the work of an interface via a "purely" abstract class. But multiple inheritance has its problems, namely the dreaded Diamond Problem


## Summary
Interfaces fulfill two goals:

1. They allow the programmer to be more abstract when referencing objects (for example, var vehicle : Vehicle, can reference any car, truck, etc... anything that is a vehicle (and not care what type it is.) This occurs at "program time".
When the vehicle.start_engine() function is invoked, the correct function associated with the real object is actually used. This occurs at "run time".

2. They require the programmer to create specific functions that are expected in an implementing class when it implements an Interface.
Again, this allows all objects in a "set" of like objects to be treated based on the "high level" type of the set, rather than on the specific type of the individual object.

