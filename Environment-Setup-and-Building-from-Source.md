## Setting up Your Environment

These instructions will help you set up a development environment so that you may submit a pull request or so that you can build FreeTube from source.  You will need the `git` and `npm` packages installed on your system in order to follow these instructions.

For building FreeTube from source only, clone down the repository:

```
git clone https://github.com/FreeTubeApp/FreeTube.git
```
If you want to contribute code, you first have to fork the project and then clone your forked repository.

Install Dependencies:

```
npm install
```

Run the application:

```
npm run dev
```

## Make / Package application:

```
npm run build
```
Running this command will create a handful of binaries for your current OS.  These will be located in the `build/` folder of the root project once created.

If you run this command on Linux, you might notice that it will fail sometime during it's run.  This is because by default it will attempt to build a wide variety of builds and most Linux systems won't have the necessary packages to create binaries for some of the selected builds.  You will need to edit [this line](https://github.com/FreeTubeApp/FreeTube/blob/development/_scripts/build.js#L23) and [this line](https://github.com/FreeTubeApp/FreeTube/blob/development/_scripts/build.js#L58) to remove the builds that are causing problems so that the other builds can be completed.
