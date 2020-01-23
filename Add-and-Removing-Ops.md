When you load your saved model on device you may see errors that tell you particular ops are not supported, such as the following:

```
Unable to load saved model, status: Invalid argument: No OpKernel was registered to support Op ...
```

In this case it is necessary to rebuild tensorflow with those ops enabled.