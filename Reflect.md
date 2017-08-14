Iffy uses go's object model as its own. For example, to find a property by string name, iffy uses [package reflect](https://golang.org/pkg/reflect). 

Note that go does not have classes per se, so struct aggregation is used instead. ```struct Child { Parent }```

This has its advantages and disadvantages:

* A golang instance can be used as a game object. ( This proves extremely useful for testing and prototyping, and is the primary motivation for this technique. )
* [package gob](https://golang.org/pkg/encoding/gob) can be used to efficiently serialize the runtime state of a game.
* Go doesn't have the concept of default values ( only zero-values ), default values have to be handled as a special case.
* Currently, a shim is needed to translate between game objects and golang pointers.
* Property lookup by name, class instance testing, and other reflection-like features are slower than a custom system might be.
* Each instance requires an amount of memory equal to its maximum possible size. ( As opposed to the size of its non-default value properties which might change over the course of play. )

## Comparison to Inform

Inform uses a prototype programming mechanism: both instances and classes are objects. When a user asks for the value of an object property, inform first checks the instance for the value and then checks the class, its parent class, and so on to the system default class. In this way, objects have default values ( the value specified by a parent class ) and any class can override the default values of its parent class.