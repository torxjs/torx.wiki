## Code Blocks

TypeScript is contained inside a code block:

```html
@{ const appName = "My Store" }
```

## Implicit Expressions

Output encoded strings to HTML:

```html
<title>@appName</title>
```

## Explicit Expressions

Output encoded strings within parentheses:

```html
<p>Total: @(price + tax)</p>
```

## Conditions

Surround code with a condition

```html
@if (cartItems.length > 0) {
    <p>You have @cartItems.length items in your cart.</p>
}
```

## Functions

Create helper functions

```html
@function button(label: string) {
    <button>@label</button>
}
<div>@button('Accept')</div>
```

## Loops

Iterate values 

```html
<ul>
    @for (item of list) {
        <li>@item</li>
    }
</ul>
```

## Comments

Torx supports single or multiline comments


```html
<head>
    @{
        @/ Single line comments work anywhere
        const header = title.toUppercase();
    }
</head>
<body>
    @/ <h1>This line will not be rendered.</h1>
</body>
```

```html
<body>
    @*
        This is a multiline comment
    *@
</body>
```
