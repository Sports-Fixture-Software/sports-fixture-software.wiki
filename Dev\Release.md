## Windows Release

```bash

# Make sure on master, and up to date:
git status

# build the application
rm -rf build
npm install -g electron-packager
npm run build

# First create 64bit build
electron-packager build --platform=win32 --arch=x64 --asar=true
# zip up sanfl-win32-x64 folder

# Second, create 32bit build
# the following command will likely fail trying to rebuild electron
# but the sqlite3 module is built first, which hopefully succeeds
./node_modules/.bin/electron-rebuild --arch=ia32
mkdir -p build/node_modules/sqlite3/lib/binding/electron-v1.4-win32-ia32/
cp node_modules/sqlite3/build/Release/node_sqlite3.node build/node_modules/sqlite3/lib/binding/electron-v1.4-win32-ia32/.
electron-packager build --platform=win32 --arch=ia32 --asar=true
# zip up sanfl-win32-ia32 folder

# Create a github release: https://help.github.com/articles/creating-releases/

```
