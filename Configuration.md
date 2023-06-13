# Configuration and Environment

## Configuration

The base application has two files: `dev-host.json` and `host.json`

The first one is loaded when the _\_IS_DEVELOPMENT\__ constant is on __true__, the second one is loaded when the constant is __false__

```json
{
    "server": [{
        "host": "localhost",
        "port": 21117
    }],
    "app": {
        "secret": "secret",
        "name": "Site Name",
        "baseApiPath": "/api/v1"
    },
    "db": {
        "tprefix": "",
        "host": "",
        "port": 3306,
        "schema": "",
        "usr": "",
        "pwd": "",
        "options": "UseAffectedRows=False;Allow User Variables=True"
    },
    "encryption": {
        "algorithm": "sha512",
        "encoding": "hex"
    },
    "email": {
        "host": "smtp.mailtrap.io",
        "port": 2525,
        "user": "",
        "pass": "",
        "from": "mail@noreply.it"
    }
}
```
The json above is the structure (I choose to not create a schema because the configurations are variable).

The configuration is loaded automatically into the `AppEnviornment` class. You can extend the configuration adding to the interface `IConfigHost` new properties. The IConfigHost represent the root of this json.

The `AppEnvironment` class is injected into all the services and controllers, and consent you to access to all the environment objects (like configs or logger) whenever you need.