<img src="https://github.com/user-attachments/assets/68b608ac-bed7-4438-b3aa-864f4c0d92c0" alt="Torx logo" width="120" />

The TypeScript template engine for Node.

Download the [Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=slulego.torx) for formatting, syntax highlighting, and snippets.

## Installation

Torx is designed to run from the command line, as an [Express](https://expressjs.com) template engine, or as a Node package.

```
npm install -g torx
```

## Syntax

Execute and render TypeScript variables using the `@` symbol.

```xml
<button>@label</button>
```

Escape `@` by using it twice, `@@`.

```xml
<p>@@username</p>
```

This example creates a square with 5 stripes.

```xml
@{
   const imageSize = 200;
   const stripeHeight = 20;
}
<svg width="@imageSize" height="@imageSize" xmlns="http://www.w3.org/2000/svg">
   @for (let index = 0; index < 5; index++) {
      <rect x="0" y="@(index * stripeHeight * 2)" width="@imageSize" height="@stripeHeight" />
   }
</svg>
```

## Usage

```
torx file.torx out/file.html
```
