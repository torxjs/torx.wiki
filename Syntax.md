## Syntax Overview
* Code Blocks
* Implicit Expressions
* Explicit Expressions
* Conditionals
* Functions
* Loops
* Comments
* Escaping

## Code Blocks
Pure JavaScript is contained inside a code block:
```html
@{
    var name = "Basic"
}
```

## Implicit Expressions
Output encoded strings to HTML:
```html
<title>@name Title</title>
```

## Explicit Expressions
Output encoded strings within parentheses:
```html
<title>@(name + ' Title')</title>
```

## Conditionals
JavaScript can be written before the first tag:
```html
@if(typeof name === 'string') {
    name = 'Creative'
    <h1>@name Header</h1>
}
```

## Functions
Create helpers or JavaScript functions:
```html
@function button(label, className) {
    <button class="@className">@label</button>
}
...
<div>
    @button('Accept', 'accept-button')
</div>
```

## Loops
Loop HTML like JavaScript:
```html
<ul>
    @for(item of list) {
        <li>@item</li>
    }
</ul>
```

## Comments
Anything inside Torx comments are removed by the server:
```html
<body>
    @* Multline comment *@
</body>
```