Several patches are applied during buiding Tensorflow. Details of them are described below.

* [Eigen Patch](#eigen-patch)
* [C++ Symbol Patch](#c-symbol-patch)

## Eigen Patch

* **Versions needed to be patched:** `v1.13.1`, `v1.12.0`, `v1.11.0`
* **Behavior without being patched:** An error will occur related to `eigen` during building with Bazel.
* **Expected behavior:** Building normally
* **References:**
  * [[Update 1] How to build and install TensorFlow GPU/CPU for Windows from source code using bazel and Python 3.6](https://medium.com/@amsokol.com/update-1-how-to-build-and-install-tensorflow-gpu-cpu-for-windows-from-source-code-using-bazel-and-c2e86fec9ef2#23b5)
  * [tensorflow/tensorflow issue #19198: __hadd() is ambiguous when EIGEN_CUDA_ARCH >= 530](https://github.com/tensorflow/tensorflow/issues/19198)

## C++ Symbol Patch

* **Versions needed to be patched:** `v1.13.1`, `v1.12.0`, `v1.11.0`
* **Behavior without being patched:** Building process will not be affected. But link errors will occur when using built library.
* **Expected behavior:** Linking symbols normally
* **Notes:** Now directly building `*.dll` is not supported by Tensorflow. The alternative way is building `libtensorflow_cc.so` and then renaming it to `libtensorflow.dll`. However, no C++ symbols are exported after building. This method is feasible but obviously not the best, which should be improved by maintainers of Tensorflow. Now [an issue closely related](https://github.com/tensorflow/tensorflow/issues/24885) is posted, with a wider request on complete support for building on Windows (e.g. properly compiling built external libraries with `.a` extension). And [a pull request](https://github.com/tensorflow/tensorflow/pull/24963) is waiting for reviewing.
* **References:**
  * [No C++ symbols exported after built libtensorflow_cc with bazel on windows](https://github.com/tensorflow/tensorflow/issues/23542)
  * [How to build and use Google TensorFlow C++ api](https://stackoverflow.com/questions/33620794/how-to-build-and-use-google-tensorflow-c-api)