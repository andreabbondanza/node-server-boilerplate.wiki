# Environment and Scripts

## Scripts

## Development 

To launch the server you can run the:

```bash
yarn dev
#or
npm run dev
```
command

This will launch the application with the _\_IS_DEVELOPMENT\__ constant on __true__, so it will load the `dev-host.json` file and will enable _logging_ and other dev utilities.

in the package json you'll find this script:

```bash
rm -fr ./dist && mkdir ./dist && node ./node_modules/typescript/bin/tsc && cp dev-host.json ./dist  && cd ./dist && node ./Startup.js debug=1
```

This command do:

1. Remove `dist` folder;
2. Create it again;
3. Compile the code;
4. Copy the `dev-host.json` file in the destination folder;
5. Changing the current working directory to dist;
6. Run the server with __debug set to 1__.

## Production 

To launch the server you can run the:

```bash
yarn prod
#or
npm run prod
```
command

This will launch the application with the _\_IS_DEVELOPMENT\__ constant on __false__, so it will load the `dev-host.json` file and will enable _logging_ and other dev utilities.

in the package json you'll find this script:

```bash
rm -fr ./dist && mkdir ./dist && node ./node_modules/typescript/bin/tsc && cp dev-host.json ./dist/  && cd ./dist && node ./Startup.js
```

This command do:

1. Remove `dist` folder;
2. Create it again;
3. Compile the code;
4. Copy the `host.json` file in the destination folder;
5. Changing the current working directory to dist;
6. Run the server without debug.

## Environment

In the folder `vscode-config` you can find pre-configured files about launch, settings and task for the execution in vscode. 
