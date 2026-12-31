# JavaScript to TypeScript migration

Moving JavaScript code to TypeScript one step at a time, up to a small full-stack app, so that mistakes show up while writing the code instead of when someone uses it.

**Status:** in progress, started December 2026. This is my work through [TypeScript: From First Steps to Professional](https://master.dev/courses/typescript-first-steps/), a course by Anjana Vakil on Master.dev.

## What's here

| Project | What gets converted | Built with |
|---|---|---|
| [`event-me`](event-me) | A full-stack events app: a web page that lists events and takes RSVPs, and the REST API behind it | Vite, Node.js, Express, SQLite |
| [`3-compiler`](3-compiler/exercise) | A module that creates users and events: interfaces, generics and compiler settings | TypeScript, Vitest |
| [`2-annotations`](2-annotations/exercise) | An event lookup script: types for data, functions and missing values | TypeScript, tsx |
| [`1-javascript`](1-javascript/exercise) | A plain JavaScript file, checked by TypeScript without converting it | TypeScript |

The code starts with bugs left in on purpose. The work is to add the types, let the compiler point at the bugs, and fix them.

## Progress

| Section | Work | Done |
|---|---|---|
| 1. Introduction | | |
| 2. TypeScript Overview | `1-javascript` | |
| 3. TypeScript Language Fundamentals | `2-annotations` | |
| 4. Configuring the TypeScript Compiler | `3-compiler`, steps 1 to 3 | |
| 5. Interfaces & Generics | `3-compiler`, step 4 | |
| 6. Client Application TypeScript | `event-me/frontend` | |
| 7. Server Application TypeScript | `event-me/backend` | |
| 8. Fullstack TypeScript | `event-me`, both sides | |
| 9. Wrapping Up | | |

My notes for each section are in [`docs/notes`](docs/notes). To see only my changes: `git diff course-start`.

## Running it

You need Node 26. Run `npm install` here once, then follow the README in each exercise folder.

`event-me` needs two terminals:

```sh
cd event-me/backend && npm install && npm run dev    # http://localhost:3000/api
cd event-me/frontend && npm install && npm run dev   # http://localhost:5173
```

## Versions

The course was made with TypeScript 5.9, so this project stays on the versions from that time. Nothing is installed globally.

| The course says | Here |
|---|---|
| `npm i -g typescript`, `npm i -g tsx` | Skip it. `npm install` in this folder already added 5.9.2 and 4.20.5 |
| `tsc …`, `tsx …` | `npx tsc …`, `npx tsx …` |
| `npm i -D <package>` | The same. `.npmrc` picks the version from when the course was made |
| `better-sqlite3` 11 | 12.10.0, the first version that supports Node 26 |

npm will mention audit fixes and install scripts. Don't run `npm audit fix`: it can change the versions.

## Credit

The starting files are Anjana Vakil's ([exercises](https://github.com/vakila/typescript-first-steps), [event-me](https://github.com/vakila/event-me)), used with permission.
