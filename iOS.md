* ### GSL build

Get [GSL 2.3](ftp://ftp.gnu.org/gnu/gsl/gsl-2.3.tar.gz)

Use [build_gsl.sh](https://github.com/mx102/Notes/blob/master/iOS/gsl/build_gls.sh) from repo

Add following in gsl/gsl_math.h after line 119 to fix error: 'gsl_finite' is unavailable

`#define gsl_finite(x) (isfinite(x))`

* ### Qt build

`./configure -xplatform macx-ios-clang -release -static -static-runtime -nomake examples -nomake tests`

* ### Check for bitcode

`otool -arch armv7 -l lib.a | grep bitcode`