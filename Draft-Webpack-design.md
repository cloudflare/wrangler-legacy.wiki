# Wrangler

## Workspace

Alternatively a monorepo, an app, etc.

The workspace is composed of [Folder](#Folder).

### Folder

It representing either an app (with worker-side routing) or a single function.

Optionnaly you can provide a webpack.config.js, that will be merged with the root one.

TODO: that's not going to work as intended. A folder Webpack configuration will be applied to the entire workspace.

#### Generation

The user can run `wrangler generate TEMPLATE` in their workspace, where template can be:
- go
- rust
- js
- emscripten

Alternatively the user should be able to point to its own templates.

### Entrypoint

The workspace has an entrypoint; an `index.js` file.

The entrypoint will contains the linkage for each folder within the workspace.

For example:
```js
import app1 from './app1/src/index.js'

addEventListener('fetch', event => {
  event.respondWith(app1.handle(event.request));
});
```

For loading a Wasm module directly (via a Webpack loader):

```js
addEventListener('fetch', async (event) => {
  const {get} = await import("./app2/src/module.wat");
  event.respondWith(new Reponse(get()));
});
```

TODO: needs clarification. Also, can we allow synchronous import of the module?

For workerspace level routing:
```js
addEventListener('fetch', async (event) => {
  const app1 = await import("./app1/src/index.js");
  const app3 = await import("./app3/src/api.go");
  const route = routeOf(event.request);

  if (route.matches(/app1/*)) {
    event.respondWith(app1.handle(event.request));
  }
  if (route.matches(/app3/*)) {
    event.respondWith(app3.handle(event.request));
  }
});
```

TODO: can we allow synchronous import of the module?

### Configuration

The workspace has two configurations;
- `wrangler.(toml|yaml|json)` file. See wiki for more information about the format.
- `webpack.config.js` file.

    By default, it will look like the following:

    ```js
    module.exports = {
      entry: "./index.js"
    };
    ```
    TODO: why is this even needed, this can be stored into wrangler. I don't think that configuration is intended for user.

## User environment

Requirements:
- wrangler (system bin)
  - wrangler-js (which would provide JS-based deps)
- node

## Wrangler semantics

### Building the workspace

Dependecies to [folders](#folder) are declared in the [entrypoint](#entrypoint), creating a graph.

Webpack will compile this graph, running the loader for matching file types.

### Deployement

The workspace emits a JavaScript file (and Wasm binaries if encoutered in the graph).

Those assets will be sent to Cloudflare's API.

## Extensions

### Multi-script deployement

When using a multi-script design and an external router, the workerspace will entirely be deployed on each script, which is not ideal.

To mitigate that, we should think about an [entrypoint](#entrypoint) that takes advantage of Webpack's DCE (aka static routing). For example;

```js
const deployedAtRouted = process.env.ROUTE;

addEventListener('fetch', async (event) => {
  if (deployedAtRouted === "/app1/*") {
    const app1 = await import("./app1/src/index.js");
    event.respondWith(app1.handle(event.request));
  }
  if (deployedAtRouted === "/app3/*") {
    const app2 = await import("./app3/src/api.go");
    event.respondWith(app3.handle(event.request));
  }
});
```

Where conditional route branches can be eliminated if the route doesn't match.

### No per folder Webpack configuration

When running `wrangler generate x`, we can edit the root `webpack.config.js` using Babel.

### Rust-only projects

"rust-only" is a user perception; wasm-bindgen will generate a JS entrypoint behind the scenes that Webpack bundle.