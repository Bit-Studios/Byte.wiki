# Modding overview
This only contains the overview on how to mod.


## overview
examplemod.js
```js
module.exports = {
    modname: "examplemod",
    registar(Game,mod,loadby){
        //cycle event
        var cycleEvent = function(){
            Game.ClientConsole.log(`examplemod detected a cycle event on ${loadby}`)
        }
        //load
        if(loadby == "client"){
            Game.load.push(function(){
                Game.eventEmitter.on('cycle', cycleEvent);
                Game.ClientConsole.log("examplemod loaded on client")
            })
        }
        if(loadby == "server"){
            Game.load.push(function(){
                console.log("examplemod loaded on server")
            })
        }
        return Game
    },
    helloClient(Game){
        Game.ClientConsole.log(`Hello World`)
        //this will only work on the client not on the server
        //if called on the server it will throw an error since ClientConsole is only on the client
    },
    helloServer(){
        console.log(`Hello World`)
        //this will work both on the client and server but,
        //it will only be seen on the client dev console (f12)
    }
}
```
## Enviroment
you have access to both node and document when working with client<br>
on server side you only have access to node
## Game

client console functions are in<br>
`Game.ClientConsole`<br>
<br>
events are all done by<br>
`Game.eventEmitter`<br>
<br>
to add a page you would use
```js
Game.Client.windows.push(
    {
        ID: "pageID",//ID of the page
        Page: "Pagefile.html",//File location (starts in /public)
        console: true//if the page has a client console | if set to false devconsole will be used
    }
)
```
make sure that you have also added the file to the `/public` folder<br>
best way to do this is to create the file in the mod `registar` function.
## Events
 event | description | return 
--- | --- | --- 
 cycle | this runs on the configured cycle speed `default: 1000` | `null`
 windowChange | this fires when a window is changed | `window` , `exists`

## Client Console
To create a client console on a custom page add the code below where you want it (you also may want to create some custom css for it depending on where you want it) `by default it will be attached to the bottom of the page`
```html
<div id="consoleDebugArea">
    <div id="consoleDebug">

    </div>
</div>
```

## folders/files
`Game.dirs` dont have / on the end so when accessing a file add `/file` or `/folder`
example 
```js
console.log(fs.readFileSync(`${Game.dirs["public"]}/some.html`,"utf-8")
```
`/public` = any files used by mods, it gets wiped on load so all files in it must be made inside a mod. you can get the folder location with `Game.dirs["public"]`<br>
`/mods` = mods folder, in config you can change the mod load order. base should always be first. you can get the folder location with `Game.dirs["mods"]`<br>
