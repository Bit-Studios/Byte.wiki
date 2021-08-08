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