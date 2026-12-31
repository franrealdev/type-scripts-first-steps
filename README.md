# TypeScript: From First Steps to Professional

My work through [this course](https://master.dev/courses/typescript-first-steps/) by Anjana Vakil on Master.dev. The exercises turn buggy JavaScript into typed code, and end with `event-me`, a small full-stack events app.

The starting files are hers ([exercises](https://github.com/vakila/typescript-first-steps), [event-me](https://github.com/vakila/event-me)), used with permission. Everything after the `course-start` tag is my work: `git diff course-start`.

## Progress

| Section | Lessons | Work | Done |
|---|---|---|---|
| 1. Introduction | 3 | | |
| 2. TypeScript Overview | 3 | [`1-javascript`](1-javascript/exercise) | |
| 3. TypeScript Language Fundamentals | 7 | [`2-annotations`](2-annotations/exercise) | |
| 4. Configuring the TypeScript Compiler | 5 | [`3-compiler`](3-compiler/exercise), steps 1 to 3 | |
| 5. Interfaces & Generics | 8 | [`3-compiler`](3-compiler/exercise), step 4 | |
| 6. Client Application TypeScript | 10 | [`event-me/frontend`](event-me/frontend) | |
| 7. Server Application TypeScript | 7 | [`event-me/backend`](event-me/backend) | |
| 8. Fullstack TypeScript | 1 | `event-me`, both sides | |
| 9. Wrapping Up | 1 | | |

What I learned in each section, in my own words, is in [`docs/notes`](docs/notes).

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
