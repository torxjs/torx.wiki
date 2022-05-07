# Express

This example demonstrates how to use Torx as a template engine in [Express](https://expressjs.com/).

Node server example **app.js**

```js
const express = require("express");
const torx = require("torx");
const app = express();

app.engine("torx", torx.express);

app.set("view engine", "torx");

app.get("/", (request, response) => {
    response.render("index", { title: "Welcome" });
});

app.listen(80, () => {
    console.log("App listening on http://localhost:80");
});
```

Torx template example **views/index.torx**

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>@title</title>
    </head>
    <body>
        <h1>@title</h1>
    </body>
</html>
```