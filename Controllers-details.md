## Controllers definition details

Create a new controller to expose a new entity API it's quietly simple.

## Naming a controller

You need to add the controller into the _controllers_ folder and the file must follow this naming rule: _mycontroller_.**controller.ts**

The controller must extends the `Controller` class to all the services (dbservices, logservices, whatever service you want) and it's also needed to execute the automatic build initialization.

So you must do something like this:

```typescript
export class AuthController extends Controller {
  public constructor(env: AppEnvironment) {
    super(env, "public/auth");
  }
}
```

I suggest you to add the _Controller_ word to your classname, for example `OrderController`. This way you can avoid collision with other object (for example an `Order` object)

**NOTE**: when you pass the `path` to the `super`, it must end **without** "/" :exclamation

Where you get via dependency injection the app environment and you pass it to the super with the controller level routing path.

## Route object and endpoints

Now, the controller will be the entry point for your API. This happen via the classes' methods definition. The idea is that every method is an endpoint and return a `Route` object.

**NOTE**: It's important that the endpoint returns the `Route` object. If not, it will cause `EXCEPTIONS` during the Routing middleware path's check.

**Route Object:**

```typescript
export type Method = "post" | "put" | "patch" | "get" | "delete";

export class Route {
  /**
   * Routing path
   */
  public readonly path: string;
  /**
   * Endpoint roles
   */
  public readonly roles: Roles[];
  /**
   * Routing regex test
   */
  public readonly test: RegExp;
  /**
   * Routing method
   */
  public readonly method: Method;
  /**
   * Create routing
   * @param path Path
   * @param roles roles
   * @param test regex
   * @param method method
   * @returns routing object
   */
  public constructor(
    path: string,
    roles: Roles[],
    test: RegExp,
    method: Method = "get"
  ) {
    this.path = path;
    this.roles = roles;
    this.test = test;
    this.method = method;
  }
}
```

## No endpoint methods

If you want add a method that is not an endpoint you can do it put the `_` character before the method name, for example a built in common method is `_registerEndpoint` (we will see soon what this method do).

```typescript
   /**
     * Regiter a new endpoint
     * @param path path of the endpoint
     * @param roles roles for the endpoint
     * @param method endopint method
     * @returns endpoint object
     */
    public _registerEndpoint(path: string, roles: Roles[], method: Method = "get"): Endpoint
    {
        return new Endpoint(this.server, this._buildRoute(path, roles, method));
    }
```

or a your method:

```typescript
export class AuthController extends Controller {
  public constructor(env: AppEnvironment) {
    super(env, "public/auth");
  }
  //this method will not be routed (if you check, you don't need to return Route object)
  public _notRoutedMethod(name: string) {
    this.log.info(`Hello ${name}`);
  }
}
```
