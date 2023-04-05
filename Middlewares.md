# Default Middlewares details

The system include two middlewares:

- The `RouteMiddleware` Is the middleware that check for public/private api, the roles/claims, manage the refresh token and check if a route exists or not;
- The `LoggerMiddleware` simply show the datetime of the request, the path and the body.

## RouteMiddleware

```typescript
export function routeMiddleware(
  env: AppEnvironment
): RequestHandler<ParamsDictionary, any, any, ParsedQs, Record<string, any>> {
  return (req, res, next) => {
    const path = getRoute(env.routes, req.path, req.method);
    const response = initSR();
    // the path exists
    if (path !== null) {
      // check if it's public
      if (path.roles.exists((x) => x === "public")) {
        next();
      } else {
        //check token
        const token = req.headers["x-auth"] as string;
        env.logger.debug(env.logger.evidence("MIDDLEWARE CHECKJWT"));
        env.logger.debug(token);
        if (token && token.split(".").length > 1) {
          try {
            const verified = verify(
              token.split(" ")[1],
              env.configHost.app.secret
            ) as JwtPayload;
            // append current user to request
            const user = {
              id: verified["id"],
              exp: verified.exp,
              name: verified["name"],
              role: verified["role"],
            } as IAuthToken;
            (req as any).user = user;
            // check the claims
            if (path.roles.exists((x) => x === user.role)) next();
            else {
              response.Error.Desc = "Forbidden resource";
              response.Message = "Invalid claims";
              env.logger.debug("\n");
              // tutto il resto
              return res.status(401).send(response);
            }
          } catch (error) {
            const err = error as any;
            if (err.name === "TokenExpiredError") {
              response.Error.Desc = err.message;
              response.Message = "Token expired";
              //token expired, ask for refresh
              return res.header("x-refresh", "1").status(401).send(response);
            }
            env.logger.debug(err.name);
            env.logger.debug(err.message);
            response.Error.Desc = err.message;
            response.Message = "Invalid token";
            env.logger.debug("\n");
            // all other errors
            return res.status(401).send(response);
          }
        } else {
          env.logger.debug("\n");
          response.Error.Desc = "No token provided";
          response.Message = "No token provided";
          return res.status(401).send(response);
        }
        env.logger.debug("\n");
      }
    } else {
      env.logger.debug("\n");
      response.Error.Desc = "Page not found";
      response.Message = "Url not found";
      return res.status(404).send(response);
    }
  };
}
```

As you can see in the code above, the `RouteMiddleware` execute these operations:

1. Check from the registered routes if the requested path exists, if not, return **404 status**;
2. Check if the path is `public` (if has the public role) and if yes, call `next()`;
3. If the path isn't public, then read the token from the `x-tag` header. If the token doesn't exists or the string is invalid, return the \*\*401 status\_\_;
4. If the string is ok, the middleware verify the sign of the **jwt** and extract the payload. If the sign is invalid it will return **401 status**;
5. If the token is expired, instead, we will return a **401 status** with the `x-refresh`. This will indicate to the client that must use the _refresh token_ to get a new token.
6. If the token verify end extraction is ok, then the middleware will check the role from the payload. If the role exists into the `Route` roles, then it will call `next()`;
7. If the role doesn't exists, it will return **401 status**.

**NOTE:** All the response are made with the [`StandardObject`](https://github.com/andreabbondanza/node-server-boilerplate/wiki/Standard-Response-Object)

## Log middleware

I refuse to explain it :joy:


## ApiKeyCheck middleware

This middleware is used to check if the api key is valid. It's used when an endpoint is registered with the field `isApi` in the custom data.


```typescript
import { ParsedQs } from "qs";
import { RequestHandler } from "express";
import { ParamsDictionary } from "express-serve-static-core";
import { getRoute, initSR } from "../common/Utils.common";
import { AppEnvironment } from "../AppEnvironment";


export function apiKeyCheckMiddleware(env: AppEnvironment): RequestHandler<ParamsDictionary, any, any, ParsedQs, Record<string, any>>
{
    return (req, res, next) =>
    {
        // if (/api\/v[0-9]+\/public/.test(req.path))
        const path = getRoute(env.routes, req.path, req.method);
        const response = initSR();
        // the path exists
        if (path !== null)
        {
            // check if it's api
            if (path.custom["isApi"] === undefined)
            {
                next();
            }
            else
            {
                const apikey = req.headers["x-api-key"] as string;
                if (env.configHost.app.apikey === apikey)
                {
                    next();
                }
                else
                {
                    response.Error.Desc = "Forbidden resource";
                    response.Message = "You cannot access this resource";
                    env.logger.debug("\n");
                    // tutto il resto
                    return res.status(401).send(response);
                }


                env.logger.debug("\n");
            }
        }
        else
        {
            env.logger.debug("\n");
            response.Error.Desc = "Page not found";
            response.Message = "Url not found";
            return res.status(404).send(response)
        }

    }
}
```

As you can see, the middleware check if the path is an api path. If yes, it will check if the `x-api-key` header is valid. If not, it will return a **401 status**.