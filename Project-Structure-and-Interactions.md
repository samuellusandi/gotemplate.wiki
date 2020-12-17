While not mandatory to be adhered to, the Project Structure is made this way to ensure the best cohesion between components (and to avoid, to the best of one's ability), heavy coupling.

### Project Structure

The project structure is as follows:
```
root/
  | - server.go
  | - .env
  | - Other Files
  | - server/
      | - apimodels/
      | - services/
      | - controllers/
      | - routes/
          | - root.go
          | - routePrefix.go
      | - utilities/
          | - responseHandler.go
```
As you can see, there are quite a few things to break down here.

### Interactions

As far as interactions go, while it's true that models are the objects thrown around the entirety of the program, *how* does it move? This section aims to explain what is the *intended* interaction between components in the code.

Codes within a lower level of hierarchy should *not* be able to interact with others at the higher hierarchy. The hierarchy of code is as follows:
1. Controllers
2. Services
3. Repositories

This means that repositories are *not* allowed to interact with services, and services are *not* allowed to interact with controllers, but the opposite isn't true. Those at the higher hierarchy *should*, as much as possible, limit any "hops" in hierarchy (that is, controllers directly accessing the repositories). If at any point controllers need to interact with repositories, they should go through a service that proxies them for it. 

A few rule of thumb as follows also apply:
1. Repositories *must not* interact with other repositories as they are strictly limited to their own data model.
2. Services can interact with other services and repositories, and can be considered the "middle man" between everything that happens in the code.
3. Controllers generally serve as the "flow controller" of the program. Who should do what, and in what order should things be done - all of this is defined in the Controller.

### API Models

API Models generally define *your* models in the code, and how it interacts with other components, is not its business if it doesn't have direct relationship. When passing around things, *always* try to use API Models and avoid `map`s and blank interfaces (`interface{}`) as they don't give clarity as to what object is being passed around.

**Always, always** prefer to use models (usually in the form of `structs`). Create necessary models when you need them. Don't shy out of creating a new model as this can save your code in the long run!