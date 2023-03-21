# Other stuff

## Naming Convections

I suggest you to follow this kind of naming convenction for the files:

`filename`.`type`.`extension`

:exclamation:NOTE: THIS KIND OF NAMING IS **OBLIGATORY** FOR **CONTROLLERS AND REPOSITORIES**:exclamation: check [here](https://github.com/andreabbondanza/node-server-boilerplate/wiki/Controllers-details) for the reason.

For example, an `User` model should be: `User`.`model`.`ts`

Another example is an interface: `IService`.`interface`.`ts`

Remembering you that is **obligatory for controllers and repositories**, another example is: `Auth`.`controller`.`ts` or `DBRepository.repository.ts`

## Routing methods into a controller

In a **controller** all the methods that doesn't starts with "**\_**" will be treated like Route method (and if they doesn't return a Route object the server will give you an exception at the start indicating the method who throw it)

```typescript
class ExampleController extends Controller {
  public constructor(env: AppEnvironment) {
    super(env, "public/example");
  }
  // This method is a Route method and returns a Route object
  public sayHelloToClient() {
    return this._registerEndpoint("/hello", ["public"]).endpoint(
      async (req, res) => {
        const response: IStandardResponse<string> = initSR();
        try {
          response.Data = "Hello client!";
          res.status(200).send(response);
        } catch (err) {
          this.log.fileLog(JSON.stringify(err));
          response.Error.Desc = (err as any).message;
          res.status(500).send(response);
        }
      }
    ).route;
  }
  //this method will not be routed (if you check, you don't need to return Route object)
  public _logHello(name: string) {
    this.log.info(`Hello ${name}`);
  }
}
```

The **controller path** passed to the `super()` in the `constructor` must not contain "/" at the end.

All the `Route` methods **must** start with "/".

## Global Constants

The `_IS_DEVELOPMENT_` global const is filled via COMMAND LINE with the `debug` argument.

```typescript
let debug = false;

for (const arg of process.argv) {
  if (arg.split("=").length > 1) {
    if (arg.split("=")[0].toLowerCase() === "debug") {
      debug = Number.parseInt(arg.split("=")[1]) > 0 ? true : false;
    }
  }
}

// indicate if the execution is in dev or prod
export const _IS_DEVELOPMENT_: boolean = debug;
```

It indicate if the server is in _dev_ or _product_ mode. It will affect stuff like the logger (or whatever thing you want, you can access to `_IS_DEVELOPMENT_` wherever you want).
