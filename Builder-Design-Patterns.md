## Notes About Builder Design Patterns

### Purpose:

* Some objects are simple and can be created in a single constructor call, but other objects require alot of operations to create.
* Having an object with 10 constructor arguments is not productive!
* Instead, opt for piecewise construction
* Builder patterns provide an **API** for **constructing an object piece-by-piece**.

