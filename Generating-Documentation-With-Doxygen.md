# Dependencies

Along with the usual [dependencies for building LMMS](Compiling#dependencies) you will also need [Doxygen](https://www.doxygen.nl/index.html).

# Generating the Documentation

Assuming you've already [cloned the source code](Compiling#clone-source-code), run the following command to configure CMake for the documentation:

```bash
cmake -B doc/build -S doc
```

Then run the following command to build the documentation:

```bash
cmake --build doc/build --target doc
```

Documentation will be generated in `lmms/doc/build/doc/`.