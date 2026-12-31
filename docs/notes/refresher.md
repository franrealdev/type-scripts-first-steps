# Refresher

One block per section. Answer the questions out loud first, then open the answers.

## 1. Introduction

**The idea in one example:**

```js
let winner = "Ana";
console.log(winner.toUpperCase());
winner = 7;
console.log(winner.toUpperCase());
```

1. What are weak types?

   <details>
   <summary>Answer</summary>

   The whole coercion part: JavaScript converts a value to another type for you. Nothing in the code says it will do that, unless you know that's how it works under the hood. `"5" + 1` is `"51"`, but `"5" - 1` is `4`.

   </details>

2. What are dynamic types?

   <details>
   <summary>Answer</summary>

   A variable can hold a different type later, and nobody checks until the code runs. JavaScript doesn't convert anything here: I put the new value in myself.

   </details>

3. In the example, which line crashes and which line caused it?

   <details>
   <summary>Answer</summary>

   Line 4 crashes, and it's caused by line 3. TypeScript points at line 3, before the code runs: `error TS2322: Type 'number' is not assignable to type 'string'.`

   </details>

**My mistake:** I said dynamic means JavaScript switches to the correct type by itself. That's coercion, so it's weak types.

**Rewatch:** "JavaScript Type Pitfalls", 8:42 to 11:24 for dynamic, 7:23 to 8:42 for weak.

**Docs:** [The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
