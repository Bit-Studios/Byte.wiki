# Game object
This doc will show you how the game object works in both the client and the server<br>
you can access this by using `Game`

## client

```js
{
    dirs: {
        base: `${__dirname}/../../../..`,
        public: `${__dirname}/../../../../public`,
        mods: `${__dirname}/../../../../mods`
    },
    load: [],
    mods: {},
    currentGame: {},
    eventEmitter: new events.EventEmitter(),
    ClientConsole: {
        consoleSection: null,
        consoleElement: null,
        use: false,
        log: log(text),
        gobottom: gobottom(),
        link: link(usePage)
    },
    Client: {
        windows: [
            {
                ID: "pageID",
                Page: "page.html",
                console: true //set to false if you have not added a console on the page (it will then use the dev console)
            }
        ],
        addWindow: addWindow(windowObj),
        ChangeWindow: ChangeWindow(windowName)
    }

}
```