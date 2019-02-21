Although it is not in the scope of what this script does, this page will give you some advice on how to use the built results on Windows. We are very glad to see your contributions to this page. 

* [Building the pip package](#building-the-pip-package)
* [Building C++ library](#building-the-c-library)

## Building the pip package

See [Build the package](https://www.tensorflow.org/install/source_windows#build_the_package).

## Building C++ library

See [this gist](https://gist.github.com/guikarist/e10dff3a4e777856cf40e44713fc2cb7) which extracts the Tensorflow library. Then set Visual Studio to link and compile with these files.

And the third-party sources are in `$sourceDir\bazel-source\external\`. Now there is no way to link the built third-party libraries.