When you load your saved model on device you may see errors that tell you particular ops are not supported, such as the following:

```
Unable to load saved model, status: Invalid argument: No OpKernel was registered to support Op ...
```

In this case it is necessary to rebuild tensorflow with those ops enabled. This is usually as simple as searching for the op name the tensorflow project, identifying the file that implements that op, and including the filename in *tensorflow/contrib/makefile/tf_op_files.txt*.

The change will usually require the addition of a file in *tensorflow/core/kernels* and perhaps one in *tensorflow/core/ops*