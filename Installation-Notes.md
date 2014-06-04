#Installation Notes
###Installing LLVM with OMP on Mac OSX
Refer to https://github.com/ucb-sejits/ctree/blob/master/doc/openmp.rst.

To ensure clang finds the system headers and libraries, configure with:

    ../llvm/configure —enable-optimized -CXX=g++ --prefix=$LLVM_BUILD_PATH

Do not put `/opt/intel/include` in your `C_INCLUDE_PATH` or `CPLUS_INCLUDE_PATH`. Clang shouldn't touch the intel compiler headers at all, because it will have trouble compiling. Copy omp.h and put it in `/usr/include`.