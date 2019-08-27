## Setting up Your Environment

These instructions will help you set up a development environment so that you may submit a pull request or so that you can build FreeTube from source.  You will need the `git` and `npm` packages installed on your system in order to follow these instructions.

Clone down the repository:

```
git clone https://github.com/FreeTubeApp/FreeTube.git
```

Install Dependencies:

```
npm install
```

Install Dev Dependencies:

```
npm install --only=dev
```

Run the application:

```
npm start
```

## Make / Package application:

Creating packages follow this structure:

```
npm run make:$OS:$ARCH:$TARGET
```

$OS: Operating system: `linux`, `win`, `mac`.

$ARCH: Architecture: `x64`, `arm`(Linux only).

$TARGET: Package target type: `zip` (All), `exe` (Windows), `dmg` (Mac), `tar` (Linux), `deb` (Debian / Ubuntu), `rpm` (Fedora)

Omitting $TARGET from the command will create all available packages available for that operating system and architecture.

If you are on a Linux machine and have the `wine`, `deb`, and `rpm` packages installed, you can make all packages with one command:

```
npm run make:all
```
### Examples

Windows .exe (Requires Wine on Linux):

```
npm run make:win:x64:exe
```
Mac .zip:

```
npm run make:mac:zip
```

Linux .deb(Requires `deb` if running on a non Debian / Ubuntu based system ):

```
npm run make:linux:x64:deb
```

The packaged files will be placed in the `dist` folder in the root directory of the project.

A list of all available commands are located in the `package.json` file of the project.  Refer to [package.json](https://github.com/FreeTubeApp/FreeTube/blob/development/package.json) for further instructions.