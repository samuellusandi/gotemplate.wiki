As a REST-focused template, adding routes is the bread and butter of this template. Within the `server` package, there is a `route` subpackage. Therein lies the file `routes.go` where you will do most of your routing work.

The part of the function you need to add as you need is the function `InitRoutes`. You do not need to worry about the rest of the code (such as the not found or no method route; it is premade by default, but if you do wish to change it, feel free to change the `notFound` and/or `noMethod` routes. Keep in mind that for some reason in this current version of go-gin, **No Method Route** is not properly handled).

### Adding a new route

Within the `InitRoute` function, to add a route, use this function: `e.{METHOD}(route, function)`. As shown in the example with the Default Controller, the syntax should become something like this: `e.GET("/api", callbackFn)`. The bare minimum for creating a new syntax is as follows:
```go
e.GET("/api/hello", func(c *gin.Context) {
	response, _ := json.Marshal(map[string]string{
		"message": "hello",
	})
	c.Data(200, "application/json", response)
})
```
What this does is create a GET route (if you need other routes, simply change `GET` to `POST`, `PUT`, or other HTTP methods) for `/api/hello`. When you run the code with this and then you access http://localhost:4000/api/hello the response should be as follows:
```json
{
    "message": "hello"
}
```

However, this seems dirty as the controller for said function is placed in the route itself. If a handler gets big, the route gets unnecessarily big as well. You should make sure that route only handles routings! So how do you deal with this? By moving the handler function separate! This is where the `controller` package comes in handy. As you can see, within the controllers package, there are `root` and `env` (if you haven't deleted it yet) subpackages. This is where you should craft your handler function.

For example, create a package named `hello` inside `controllers`, then create `hello.go` within. Then, you can simply move the contents of the function above inside the `hello.go` file, like this:
```go
package hello

import "github.com/gin-gonic/gin"

func HandleHello(c *gin.Context) {
	response, _ := json.Marshal(map[string]string{
		"message": "hello",
	})
	c.Data(200, "application/json", response)
}
```

Then, your function should be changed to simply:
```go
import "yourpackagenamehere/controllers/hello"

// InitRoutes
e.GET("/api/hello", hello.HandleHello)
```

That way, your code will stay clean between the routes and the actual implementation.

### Response Wrapper

This template comes with a response wrapper that you can find in `server/utilities/resposneHandler.go`. As you know by now, we're working mostly with JSON data type, and therefore will need to handle JSON Marshaling. Don't fret; the response handler already does it for you. All you need to do is simply tell it what it needs to marshal, and it will wrap the response for you. Additionally, if any error comes by during the marshaling, the output will be changed to error on its own, so you do not have to worry about the actual response value itself.

Code without the marshalling 
```go
func HandleHello(c *gin.Context) {
	response, _ := json.Marshal(map[string]string{
		"message": "hello",
	})
	c.Data(200, "application/json", response)
}
```

Code with response wrapper
```go
func HandleHello(c *gin.Context) {
	response, _ = CraftJSONResponse(map[string]string {
		"message": "hello",
	}, c.Request.URL.String(), c.Request.Method)
	c.Data(200, "application/json", response)
}
```

Now you may ask: why go through the trouble? First of all, this is to ensure that in the case the marshaling fails, you still have a json response value to go off of. Additionally, it helps if you have a more structured models (as you're not passing a map to the `CraftJSONResponse`, but instead an actual model). You can see this in the `server/controller/root/default.go` on the actual implementation that uses this.

### Routing Best Practices

While far from perfect, to make sure your code stays tidy, here are a few things you need to pay attention to (or avoid doing):
1. Do not use nameless functions (i.e. lambda or anonymous functions) as you have seen in the previous section. Separate the implementation with the routes! (The `Route Not Found` and `No Method` are the sole exceptions, *however*, they too can be separated into their own packages. Expect that to happen in the near future for improvements).
2. Do not put anything in the root packages of `apimodels`, `controllers`, `repositories`, and `services` unless absolutely necessary. This is to ensure that the structure is honored and to reduce clutter.
3. The HTTP Error Code *should* match what is happening! For example, do not to return error code 200 for a failing result even if you handle it well and show the error message!
4. Use the ResponseWrapper! It wraps errors just in case your model is botched, and it will format your response into a standardized format. All that goes through the ResponseWrapper will output:
```json
{
    "data": {}
}
```

### Adding a Middleware

Adding a middleware such as authentication routes is currently not implemented, however will be implemented in a future version. This documentation will be updated to reflect it.