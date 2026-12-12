# @slim-lang/convert

Converts JavaScript and TypeScript to [Slim](https://github.com/cdmtn/slim-lang). Only what has to change is changed, so formatting and comments stay, and the converted code behaves like the original.

[Documentation](docs/index.md) ⋅ [Getting started](docs/01-start.md) ⋅ [Command line](docs/03-cli.md) ⋅ [JavaScript API](docs/04-api.md)

## What it changes, and what it keeps

The converter edits the source text instead of printing a new file from a syntax tree. Only the code that has to change is touched: indentation, blank lines, quotes and comments stay where they were, so the result reads like your code and a diff against the original is short.

The goal is the same behaviour, not the most idiomatic Slim. Two examples:

- an `interface` becomes a `trait`, because both describe the shape of an object;
- an `enum` stays a frozen object with the same values and the same reverse mapping, because a Slim `enum` value is not a number or a string, and code that compares, stores or sends those values would break.

Slim checks types when the code runs, and TypeScript doesn't. A TypeScript type that Slim can't describe exactly (`Partial<T>`, `keyof T`, a mapped type) becomes `any` with a note, so the converted code doesn't refuse values that the original accepted.

## Install

Requires Node.js 22.12+. `@slim-lang/core` (`>=1.2.16`) is an optional peer dependency: with it, the result is compiled, Slim's errors are reported, and the ones that can be fixed without changing behaviour are repaired.

```bash
npm i -D @slim-lang/convert @slim-lang/core
```

## Quick example

`src/user.ts`, one of two files in `src`:

```ts
export interface User {
    name: string
    age?: number
}

export function greet(user: User): string {
    return `Hello, ${user.name}!`
}
```

```bash
npx slim-convert src
```

```text
2 of 2 files converted, 0 error(s), 0 warning(s), 0 note(s)
```

`src/user.slim`:

```js
export trait User {
    name: string
    age?: number
}

export func greet(user: User) -> string {
    return `Hello, ${user.name}!`
}
```

Each `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts` and `.tsx` file gets a `.slim` file next to it. `.d.ts` files, `node_modules`, `coverage`, `slim-dist`, hidden folders and any folder named `build` or `dist` are skipped.

All flags, output paths and exit codes: [Command line](docs/03-cli.md). Converting from code: [JavaScript API](docs/04-api.md).
