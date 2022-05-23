Use the Torx compiler with Node.

```ts
import * as torx from "torx";

const output = await torx.compile(`<h1>@header</h1>`, { header: "Hello World!" });

console.log(output);
```
> Output: `<h1>Hello World!</h1>`