**Object-oriented programming (OOP)** models software as **objects** that combine data and the code that operates on it, instead of as a sequence of procedures. It is the dominant way modern software is built, and several of its principles are security principles in their own right.

## Core Terms

| Term                  | Meaning                                                                                                                           |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Class**             | The template that defines an object's data and behaviour                                                                          |
| **Object**            | An **instance** of a class, with its own data                                                                                     |
| **Method**            | A function the object can perform                                                                                                 |
| **Message**           | A request sent to an object to invoke a method                                                                                    |
| **Inheritance**       | A subclass takes on the attributes and methods of a parent class and adds or changes its own                                      |
| **Polymorphism**      | The same message produces different behaviour depending on the object that receives it                                            |
| **Polyinstantiation** | Creating a new instance of an object with different values than the original (see [[Database Security]] for the database meaning) |

## Principles with a Security Effect

- **Encapsulation (data hiding)** — an object's internal data can be reached **only through its methods**. Other code cannot read or change it directly, which enforces a single controlled interface (the same idea as an access control point, see [[Secure Design Principles]]).
- **Abstraction** — users of an object need to know *what* it does, not how, so internals can be changed or fixed without breaking callers.
- **Reuse** — a tested class is used again instead of rewritten, which reduces new defects but spreads any flaw it has.

## Cohesion and Coupling

These describe design quality and map directly to how easily code can be understood, tested, and secured:

- **Cohesion** — how focused a module is on one task. **High cohesion is good**: a single-purpose module is easier to review and test.
- **Coupling** — how much a module depends on others. **Low coupling is good**: a change or compromise in one module does not ripple through the rest, and modules can be replaced or tested independently.

The aim is **high cohesion and low coupling**. Microservices are the same principle at the architecture level (see [[Microservices, IaC, and Immutable Architecture]]).

## Distributed Objects

Objects can run on different systems and call one another across a network, through **object request brokers** (CORBA, Microsoft's DCOM and its successors) that locate objects and pass messages. This is the ancestor of today's web services and APIs (see [[Application Programming Interfaces]]), and it carries the same concern: the network call must be authenticated and its input validated.

## Key Points

- **Class** is the template, **object** is the instance, **methods** are its behaviours, **messages** invoke them.
- **Encapsulation hides data behind methods**, which is the security-relevant property.
- **Inheritance** passes behaviour down; **polymorphism** lets the same message do different things.
- **High cohesion, low coupling** is the quality target, and it makes code easier to secure.
