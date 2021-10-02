# Game object
This doc will show you how the game object works in both the client and the server<br>
you can access this by using `Game`

## client

```js
{
    dirs: {
        base: `${__dirname}/../../../..`,           // base game folder 
        public: `${__dirname}/../../../../public`,  // /public folder
        mods: `${__dirname}/../../../../mods`       // /mods folder
    },
    load: [],                  // functions to be ran on load
    mods: {},                  // required mods are put here `Game.mods["mod name"].somefunction()`
    currentGame: {},           // current game thats running can be accessed here
    eventEmitter: new events.EventEmitter(),// all events are ran through this
    ClientConsole: {           // client console
        consoleSection: null,  // ignore
        consoleElement: null,  // ignore
        use: false,            // this is true if the page has a client console
        log: log(text),        // just like console.log()
        gobottom: gobottom(),  // sends the console to the bottom
        link: link(usePage)    // links the console to the page
    },
    Client: {                     // client stuff should be put here
        windows: [                // list of windows (pages) that can be used
            {
                ID: "pageID",     // used by ChangeWindow()
                Page: "page.html",// file in /public folder
                console: true     // set to false if you have not added a console on the page (it will then use the dev console)
            }
        ],
        addWindow: addWindow(windowObj),       // easy way to add a window (not yet implemented just use Game.Client.windows.push())
        ChangeWindow: ChangeWindow(windowName) // Changes the current window `exists` is true if the page is found
    }

}
```
* `dirs` useful dirs for modders since electron does strange stuff and writing out ../../../../ every time does get annoying.
* `load` this is a list of functions to run on load, you can add functions here in a mods `registar` function to have code ran after all the mods are added. to do this all you need to do is `Game.load.push(somefunction())`.
* `mods` this is all the mods that have been required, any mod can access here to use another mods functions. useful if you create a core mod or community mod with a ton of common functions.
* `currentGame` is where all the data for the current game is stored, check the **[wiki](https://github.com/Bit-Studios/RPG/wiki/currentGame)** page for currentGame for more info.
* `eventEmitter` is used to detect when events are ran, for all events check the events **[wiki](https://github.com/Bit-Studios/RPG/wiki/events)** page for more info.
* `ClientConsole` can be used like console.
* `Client` client is used for anything to do with the games window.
  * `windows` is the list of pages in the game that can be used at any time
    * `ID` is used by `ChangeWindow` when you want to change what page is displayed
    * `Page` is what the file is called, the files are stored in /public and are created beforehand in a mod file. **/public is cleared on start**
    * `console` if you add a ClientConsole on the page you will want to set this to true so it gets used, if you set this to false the dev (f12) console will be used when using `ClientConsole.log()`


## server

```js
{
    dirs:{
        base:`${__dirname}`,
        public: `${__dirname}/public`,
        mods:`${__dirname}/mods`
    },
    load: [],
    mods: {},
    currentGame: {},
    eventEmitter: new events.EventEmitter(),
    ClientConsole:{
        log: function(text){console.log(text)}
    },
    api:{
        GET:{

        },
        POST:{

        },
        PUT:{

        },
        DELETE:{

        }
    }
}
```
* `dirs` useful dirs for modders since electron does strange stuff and writing out ../../../../ every time does get annoying.
* `load` this is a list of functions to run on load, you can add functions here in a mods `registar` function to have code ran after all the mods are added. to do this all you need to do is `Game.load.push(somefunction())`.
* `mods` this is all the mods that have been required, any mod can access here to use another mods functions. useful if you create a core mod or community mod with a ton of common functions.
* `currentGame` is where all the data for the current game is stored, check the **[wiki](https://github.com/Bit-Studios/RPG/wiki/currentGame)** page for currentGame for more info.
* `eventEmitter` is used to detect when events are ran, for all events check the events **[wiki](https://github.com/Bit-Studios/RPG/wiki/events)** page for more info.
* `ClientConsole` can be used like console.
* `api` rest api system for user interaction with the server
