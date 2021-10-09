# API system
Basic API
```js
Game.api.registar(function(req, res) {
   res.writeHead(200, { 'Content-Type': 'application/json' });
   res.write(`{"some":"api"}`)
   res.end()
},"_some_api","GET")
```

## breakdown
`Game.api.registar()` requires 3 components to work
* API function - this is whats ran when the user access the API
* API address - the rest address that the user will use to access this API (NOTE: replace `/` and `\` with a `_` )
* Method - the html method used with the API

## Manual ways to use the API system
```js
//alternative way to set an API
Game.api["GET"]["_some_api"] = {
   api: SomeFunction()
}

//all API's under a method (this is an object not an array)
Game.api["GET"]
``` 