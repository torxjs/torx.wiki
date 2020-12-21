Torx templates running on a Node server:

```js
var express = require('express')
var app = express()
var torx = require('torx')

const PORT = process.env.PORT || 80

torx.config({
    debug: false,
    symbol: '@',
    defaultLayout: 'layout.torx',
    partialViewDir: './views/partials/'
})

app.get('/', function (req, res) {
    torx.renderView('views/index', {
        name: 'Creative Title'
    }, function (error, html) {
        if (error) {
            res.writeHead(500, { 'Content-Type': 'text/html' })
            res.end(error.stack)
        } else {
            res.writeHead(200, { 'Content-Type': 'text/html' })
            res.end(html)
        }
    })
})

app.listen(PORT, () => {
    console.log(`App listening on http://localhost:${PORT}`)
    console.log('Press Ctrl+C to quit.')
})
```