---
title: Getting Started
description: Setup development environment and take first steps
tags:
  - Development
  - contributing
  - getting started
sidebar_position: 1
---

# Getting Started

Follow setup instructions below to deploy local copy of the project. This will
allow you to start with development.

## Setup

### Create development environment

You need to have [docker](https://docs.docker.com/engine/install/) and [compose](https://docs.docker.com/compose/cli-command/) installed first.

```bash
# Create config file
cp ./config/local.config.js.docker-example ./config/local.config.js
# Get the dump
wget https://archive.varlamov.me/pastvu/github/pastvu.gz
# Install node modules
docker compose run --rm app npm install
# Start the application
docker compose up
```

Then navigate to `http://localhost:3000` and login with the default user `admin`/`admin`.

Data store and Mongo database are using persistent storage (located on volumes), so you can re-create containers without losing the data. If you change code related to server side operation, you will need to restart containers after change to take effect. If you need to delete volumes, execute `docker compose down -v`.

#### Service instances

Running `docker compose up` starts all service instances according to
`docker-compose.yml` configuration:

* MongoDB - database (required)
* Redis - data store (required)
* app - main application (required)
* worker - task runner
* notifier - service that sends out notifications (emails)
* uploader - service responsible for uploading images
* downloader - service responsible for downloading image
* sitemap - sitemap generator

It's not strictly necessary to start all of them locally, only `app` is
required, which can be started with databases using `docker compose up app`,
but if you want to work with images make sure you started corresponding services
as well.

#### Email notifications

Mailpit web interface is listening on `http://localhost:1080`, which can be used to view emails which app has sent out.

### Configuring

Local configuration is located in `config/local.config.js`, which you created from `config/local.config.js.docker-example` during setup. Containers will not start if this file is missing. Default configuration is located in `default.config.js` file, it's just a JavaScript file, and its object is passed to the `local.config.js` as an argument. You can modify any of the props and return the final version of the config. Remember, don't change `default.config.js` unless you are altering the default project configuration for a purpose. `config/local.config.js.` is in `.gitignore` and you can change it locally as much as you want without affecting others.

Depending on the `client.hostname` prop in your `local.config.js`, you may modify your hosts file to associate that domain with your localhost. There are different ways to modify hosts file on different OS that you can google, for example, on macos you do `sudo nano /etc/hosts`. And assuming you have the default setting `pastvu.local`, you need to update hosts file with
```
127.0.0.1       localhost pastvu.local
```
It is important that `client.hostname` is matching hostname of machine where you run browser, as it is used as cookie domain internally. Having it wrong will result in logout on page refresh and other authentication related issues.

### Frontend changes

Frontend assets (JavaScript, LESS styles and Pug templates) are built into the
`public-build/` directory when the `app` service starts. To rebuild them as you
edit, without restarting the app, run the watcher in a separate terminal:

```bash
docker compose exec app npm run watch:assets
```

Refresh the page after each rebuild, there is no hot reload. Build errors are
shown in the watcher output, and it keeps running.

Restart the watcher after changing static files (images, fonts),
`.browserslistrc` or build configuration in `bin/`.

### Logs

As we run node in docker environment, each service container has own logs that
can be accessed using `docker logs <container name>` command. Aggregated logs
output is also shown in terminal where `docker compose up` is executed.

Internally, each node instance outputs logs to `STDOUT`. Log level is set to `ALL` when run in development environment.

Defining `config.logPath` in config file enables file logging into specified path (make sure it is writable) according
to the logic:
- Write all logs output to `all.log` (excluding express logs)
- Write logs of level `ERROR` and above to `errors.log`
- Write Express logs of level `ERROR` and above to `http-errors.log`

### Node updates

When node version requirement is changed, you application run environment needs to be updated. To do
that, rebuild `pastvu_node` image and install dependencies, then start
application as normal.

```bash
# Build and tag pastvu_node using current node version requirements.
docker compose build
# Install node modules
docker compose run --rm --no-deps app npm install
# Start the application
docker compose up
```

## Coding style

Coding style is verified by eslint and stylelint. Run the checks using
`npm run lint` and `npm run lint:styles` respectively. Some of the style issues
can be fixed automatically using `npm run lintfix` and
`npm run lint:styles -- --fix`.

## Tests

We are using [Jest](https://jestjs.io/) testing framework. Although, we are in
early stages of adding tests for existing code. It is generally a good idea to
supply your contribution along with tests where possible. To run tests locally,
execute `npm run jest`. If you need to supply any [CLI
options](https://jestjs.io/docs/cli), call it as `npm run jest -- --verbose=true`.

In order to run test with a name that matches the regex, use `-t` (alias of
`--testNamePattern=<regex>`) param. For example, to run tests containing 'auth' in the name execute:

```
npm run jest -- --verbose=true -t auth
```

You can also run entire test suite by executing `npm test`. This will include
linters run to verify coding style.

## Debugging

The `DEBUG` environment variable is used to enable debug output and filter it.
If you are using docker, you can add it to default extension fields in compose
file. For example, to enable debug output in all running node instances and
output all debug information excluding noisy babel and log4js namespaces,
specify:

```yaml
x-defaults: &app-image
    image: pastvu_node
    environment:
      - NODE_ENV=development
      - DEBUG=*,-babel*,-log4js*
```

For more information on syntax refer to `debug` package
[docs](https://www.npmjs.com/package/debug#wildcards).

### Using inspector client

It is possible to debug application using Node.js inspector client when
required. There are several [clients
available](https://nodejs.org/en/docs/guides/debugging-getting-started/#inspector-clients),
although most straightforward option is using Chrome DevTools. Open
`chrome://inspect` in Chromium based browser and make sure you have
`localhost:9229` configured at "Discover network target". Now you need to start
application with inspector agent enabled:
```
docker compose run --rm -p 9229:9229 -p 3000:3000 app npm run inspect
```

Under "Remote target" section in inspector tab you will see a new running instance that you can use for debugging.

In the case when application can't be started at all, you can use inspector with an
option to break before user code starts:
```
docker compose run --rm -p 9229:9229 -p 3000:3000 app npm run inspect-brk
```

In this case execution will stop at the first line of code, allowing you to
run inspector client and control execution flow.

## Troubleshooting

* If you are using docker inside VM and accessing app from host OS (or any other scenario where web client host may differ from the host where you run docker), make sure that `client.hostname` in your `config/local.config.js` is matching domain name that client uses to access the app. This setting is used for cookies domain, so having it wrong will result in session being cleared on page refresh.
