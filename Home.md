Welcome to the tensorflow-ios-framework wiki!

## First Time Configuration

You're going to be compiling Tensorflow on macOS. If this is your first time compiling Tensorflow, you'll need to do a couple things first.

Install Xcode and ensure you have a simulator installed in the Components preferences.

Install the Xcode command line tools. If you've already been using Xcode you should already have these installed. If not, continue.

Install [Homebrew](https://brew.sh/). As part of its installation the Xcode command line tools will also be installed.

After installing Homebrew, xcode-select may point to the wrong active developer directory, which controls which copy of the developer tools are used. Reset to the default directory and confirm it is correct:

```
$ sudo xcode-select -r
$ sudo xcode-select -p
/Applications/Xcode.app/Contents/Developer
```

You should see some path with *Xcode.app* in it **and not** */Library/Developer/CommandLineTools*.

Next use brew to install a number of additional utilities:

```
$ brew install automake
$ brew install libtool
```

## Building Tensorflow

Clone doc.ai's [Custom build of Tensorflow](https://github.com/doc-ai/tensorflow) and switch to the active custom development branch, currently *r1.15.doc.ai*.

Change directories into *tensorflow/contrib/makefile/* and run the following command:

```
$ ./build_all_ios.sh
```

Compile time is roughly 30 minutes on a top of the line iMac, so grab yourself a cup of coffee and come back.

When finished you'll find the build output in the *gen* directory, with the tensorflow build at *gen/lib*.

The protobuf library can be found at *gen/protobuf_ios/lib*.

The nysnc library be found at *downloads/nsync/builds/lipo.ios.c++11*.

## Composing the Framework

Once the build is complete you can compose this framework by running the following script from the same directory:

```
$ ./create_full_ios_frameworks.sh
```

The framework will be placed in the local *gen/ios_frameworks* directory.

## Customizing Available Ops

Add the op's op file and kernel file to *tf_op_files.txt* and rebuild.

To date it's been unnecessary to make changes to *tf_pb_text_files.txt* or *tf_proto_files.txt*.

Learn more about [customizing the ops in your build](https://github.com/doc-ai/tensorflow-ios-framework/wiki/Add-and-Remove-Ops).

## Adding SavedModel to Tensor/IO

It is actually Tensor/IO's responsibility to vend the SavedModel code, which is not included during the Tensorflow build step. But because we must also generate correctly versioned protobuf source files, which is done by building tensorflow for macOS, I have included this step here.

You should only need to do this if you are building a new version of tensorflow for the first time and need to update the SavedModel code in Tensor/IO.

First install [bazelisk](https://github.com/bazelbuild/bazelisk), a version manager for bazel which transparenty ensures you are using the correct version of bazel:

```
$ brew install bazelisk
```

And symlink *bazel* to it:

```
$ ln -s /usr/local/bin/bazelisk /usr/local/bin/bazel
```

From the tensorflow repo's root directory, configure it for a build. The default options should all be fine:

```
$ ./configure
```

Finally, build tensorflow for Darwin:

```
$ bazel build --config=opt //tensorflow:libtensorflow_cc.so
```

The files that must be added to Tensor/IO's *Classes/TensorFlow/SavedModel/* directory include:

- The C/C++ files in *tensorflow/cc/saved_model/*, including headers, but not including tests
- *saved_model.pb.h* and *saved_model.pb.cc* in *bazel-genfiles/tensorflow/core/protobuf/*

If you are updating these files, you should also add them to the *saved_model* directory in the [tensorio-tensorflow-ios](https://github.com/doc-ai/tensorio-tensorflow-ios) pod repo.

~

Last updated 6/1/20