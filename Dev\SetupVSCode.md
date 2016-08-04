# Setting up Visual Studio Code & Electron

1. Install Visual Studio Code.
1. Install [[node.js|https://nodejs.org]] v6 or greater.
1. Start Visual Studio Code.
1. Create a Project. File -> Open Folder, select an empty folder.
1. Create a folder `app` in your project.
1. Create a file `package.json` in `app` with contents:

    ```javascript
    {
      "name" : "my_app_name",
      "version" : "0.1.0",
      "main" : "main.js",
      "dependencies" : {
        "electron-prebuilt": "*"
      }
    }
    ```

1. Create a file `main.js` in `app` with contents:

    ```javascript
    const {app, BrowserWindow} = require('electron')

    // Keep a global reference of the window object, if you don't, the window will
    // be closed automatically when the JavaScript object is garbage collected.
    let win

    function createWindow () {
      // Create the browser window.
      win = new BrowserWindow({width: 800, height: 600})

      // and load the index.html of the app.
      win.loadURL(`file://${__dirname}/index.html`)

      // Open the DevTools.
      win.webContents.openDevTools()

      // Emitted when the window is closed.
      win.on('closed', () => {
        // Dereference the window object, usually you would store windows
        // in an array if your app supports multi windows, this is the time
        // when you should delete the corresponding element.
        win = null
      })
    }

    // This method will be called when Electron has finished
    // initialization and is ready to create browser windows.
    // Some APIs can only be used after this event occurs.
    app.on('ready', createWindow)

    // Quit when all windows are closed.
    app.on('window-all-closed', () => {
      // On macOS it is common for applications and their menu bar
      // to stay active until the user quits explicitly with Cmd + Q
      if (process.platform !== 'darwin') {
        app.quit()
      }
    })

    app.on('activate', () => {
      // On macOS it's common to re-create a window in the app when the
      // dock icon is clicked and there are no other windows open.
      if (win === null) {
        createWindow()
      }
    })

    // In this file you can include the rest of your app's specific main process
    // code. You can also put them in separate files and require them here.
    ```

1. Create file `index.html` in `app` with contents:

   ```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    We are using node <script>document.write(process.versions.node)</script>,
    Chrome <script>document.write(process.versions.chrome)</script>,
    and Electron <script>document.write(process.versions.electron)</script>.
  </body>
</html>
    ````

1. Right click `app` and select 'Open in Command Prompt'.
1. Enter: `npm install`. Exit command prompt, return to Visual Studio Code.
1. Press `Ctrl+Shift+B`, select 'Configure Task Runner' button.
1. Enter the following for `tasks.json`:

    ```javascript
    {
        // See https://go.microsoft.com/fwlink/?LinkId=733558
        // for the documentation about the tasks.json format
        "version": "0.1.0",
        "command": "app\\node_modules\\electron-prebuilt\\dist\\electron.exe",
        "args": ["app\\"]
    }
    ```

1. Build app `Ctrl-Shift-B`. Should see Hello World app.

