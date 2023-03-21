# Server

## Application

Start an application with this library it's quite simple.

The server application _entry point_ is the file `Startup.ts`.

The following code is the example from the base template of the library:

```typescript
const server = new App(express(), _IS_DEVELOPMENT_);

server
    .appSetup((app) =>
    {
        app.use(express.json());
        app.use(cors())
    })
    .appCustomMiddlewares(
        (env: AppEnvironment) => (req, res, next) =>
        {
            env.logger.debug(env.logger.evidence("NEW REQUEST :\n STARTS MIDDLEWARES------------------------------\n"));
            next();
        },
        log,
        routeMiddleware,
        (env: AppEnvironment) => (req, res, next) =>
        {
            env.logger.debug(env.logger.evidence("ENDS MIDDLEWARES------------------------------\n"));
            next();
        })
    .listen((env) =>
    {
        env.logger.log("listening on " + env.logger.evidence(env.configHost.server.port.toString()))
    })

```

There are three phases after you intiialize the server application:

1. __Application Setup__: Calling the `appSetup` method you are able to customize directly the Express instance, for example using the json or the cors);
2. __Custom Middlewares Setup__: Calling the `appCustomMiddlewares` you are able to pass a list of middlewares (they follow the same configuration for the Express Application Middlewares). In this example we use two anomymus function to add just log middlewares. After we have two other middlewares, one for the `log` and another for the `routing`;
3. __Listening__: Calling the `listen` method we start the server. We can pass a callback that contains the environment (see next chapter);