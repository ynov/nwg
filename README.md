

Building (using GCC by default):

    make deps && make -j4

... or if you prefer clang:

    make deps TOOLSET=clang && make CXX=clang++ -j4

**Note:** The `make deps` target bootstraps and installs the Boost libraries located in the `deps/boost/` directory.
