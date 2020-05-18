Welcome to the tensorflow-ios-framework wiki!

## First Time Configuration

You're going to be building Tensorflow on macOS. If this is your first time building Tensorflow, you'll need to do a couple things first.

Install automake:

```
$ brew install automake
```

## Building Tensorflow

Clone doc.ai's [Custom build of Tensorflow](https://github.com/doc-ai/tensorflow) and switch to the active custom development branch, currently *v1.13.0-rc2-ios-fixes*.

Change directories into *tensorflow/contrib/makefile/* and run the following command:

```
$ ./build_all_ios.sh
```

~

Last updated 5/18/20