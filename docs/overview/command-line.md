---
title: Command line usage
description: Using the command line interface of Lume
order: 2
---

Lume provides the `lume` command that can be run with `npx` or in the scripts of the `package.json` file (the `serve` and `build` scripts).

## Lume CLI

The [`@lumeland/cli`](https://www.npmjs.com/package/@lumeland/cli) package is a tiny utility to run Lume easier.
- It detects automatically the package manager used (pnpm, yarn or npm).
- Provides some special flags to set [environment variables](../configuration/env-variables.md).
- The `lume init` command is equivalent to `npm create lume`.
- Makes easier to run archetypes. For example `lume create-post` command is equivalent to `npx lume run create-post`.

This package **is not needed** to run Lume, but it can be useful and more convenient for some heavy users. If that's your case, run `npm install @lumeland/cli -g` to install it.

## Build the site

Run the following to build your website:

<lume-code>

```sh {title="npm"}
npm run build
```

```sh {title="pnpm"}
pnpm build
```

```sh {title="yarn"}
yarn build
```

```sh {title="Lume CLI"}
lume
```

</lume-code>

This command compiles the source files to HTML and save them into the dest
directory (usually `_site`).

## Start a local server

Typically you will want to start a local server and open the site in your
browser. To do that, use the `serve` script:

<lume-code>

```sh {title="npm"}
npm run serve
```

```sh {title="pnpm"}
pnpm serve
```

```sh {title="yarn"}
yarn serve
```

```sh {title="Lume CLI"}
lume serve
lume -s
```

</lume-code>

This command initializes a **local web server** and starts **watching the
changes** of the source files. If you edit any file, Lume will detect this
change, rebuild the site and refresh your browser automatically. The local
server uses the port `3000` by default but you can change it with the `--port`
(or `-p`) argument. For example:

<lume-code>

```sh {title="npm"}
npm run serve -- --port=8000
```

```sh {title="pnpm"}
pnpm serve --port=8000
```

```sh {title="yarn"}
yarn serve --port=8000
```

```sh {title="Lume CLI"}
lume serve --port=800
```

</lume-code>

To watch changes without starting a local server, use the `--watch` argument:

<lume-code>

```sh {title="npm"}
npm run build -- --watch
```

```sh {title="pnpm"}
pnpm build --watch
```

```sh {title="yarn"}
yarn build --watch
```

```sh {title="Lume CLI"}
lume --watch
```

</lume-code>

## Debug

Use the `--inspect, -i` flag to start an
[inspector server](https://nodejs.org/api/inspector.html). Then,
you can open the `chrome://inspect` URL in any Chromium-based browser and add
breakpoints to debug your code:

<lume-code>

```sh {title="npm"}
npm run build -- --inspect
```

```sh {title="pnpm"}
pnpm build --inspect
```

```sh {title="yarn"}
yarn build --inspect
```

```sh {title="Lume CLI"}
lume --inspect
```

> [!note]
>
> Use the keyword [`debugger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/debugger) to create a breakpoint.

</lume-code>

The flag `--dry-run` builds the site without writing the output to the disk, returning an error if the build generated any error, which is useful for CI
testing:

<lume-code>

```sh {title="npm"}
npm run build -- --dry-run
```

```sh {title="pnpm"}
pnpm build --dry-run
```

```sh {title="yarn"}
yarn build --dry-run
```

```sh {title="Lume CLI"}
lume --dry-run
```

</lume-code>

## Help

To show all available commands and options:

<lume-code>

```sh {title="npm"}
npx lume -h
```

```sh {title="pnpm"}
pnpm lume -h
```

```sh {title="yarn"}
yarn lume -h
```

```sh {title="Lume CLI"}
lume -h
```

</lume-code>