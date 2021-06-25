Use Torx with Node.

`const torx = require('torx')`

# Functions

**config(settings: object)**
The settings:
```
{
    debug: false,
    symbol: '@',
    defaultLayout: 'layout.torx',
    partialViewDir: './views/partials/'
}
```

**compile(script: string)**

Compiles a Torx string and returns a function.

**getView(filePath: string, callback: function)**

Returns a string from the file.

**renderView(url: string, data: object, callback: function(error, html))**

Generates a file that includes the defined layout.

**renderPartial(url: string, data: object, callback: function(error, html))**

Generates a file that does not include a layout.