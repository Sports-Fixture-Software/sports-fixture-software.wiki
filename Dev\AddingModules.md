# Adding Modules

1. Open a terminal from `sanfl` folder.
1. Install the module:  
   `npm install <modulename> --save`  
   The `--save` option updates `package.json` so the new module will be added for the other developers.
1. Add the typings. The typings are for Typescript.
  1. `./node_modules/.bin/typings install <modulename> --save --global`  
  The `--save` option updates `typings.json` so the new module will be added for other developers. I don't know what `--global` is for, but it is consistent with the modules added by @michahump.
  1. If the following is displayed:  
  `Unable to find "modulename" ("npm") in the registry.`  
  then try adding `--source dt` to the command:  
  `./node_modules/.bin/typings install <modulename> --save --global --source dt`
1. Refresh Visual Studio Code to pick-up the changes.
1. In Typescript, can now use:

    ```typescript
    import * as modulename from 'modulename';

    // for example:
    import * as sqlite from 'sqlite3';
    ```

## Native Node Modules
Native modules are modules written in C or C++. Sqlite3 is a native module. Native modules need to be compiled against the same ABI as Electron. Currently there isn't a pre-compiled Sqlite3 for Electron 1.3.2.

To rebuild: (this needs tidying up)

1. `npm install npm -g`
1. `electron-rebuild` in dev dependencies in package.json
1. `npm install`
1. `./node_modules/.bin/electron-rebuild`  
    You get some errors, but Sqlite3 builds.
1. `mkdir -p build/node_modules/sqlite3/lib/binding/electron-v1.3-win32-x64`
1. `cp node_modules/sqlite3/build/Release/node_sqlite3.node build/node_modules/sqlite3/lib/binding/electron-v1.3-win32-x64/.`

From:
* https://github.com/electron/electron/blob/master/docs/tutorial/using-native-node-modules.md