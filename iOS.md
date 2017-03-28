* **GSL build**

Get [GSL 2.3](ftp://ftp.gnu.org/gnu/gsl/gsl-2.3.tar.gz)

Use build_gsl.sh from repo

Add following in gsl/gsl_math.h after line 119 to fix error: 'gsl_finite' is unavailable

#define gsl_finite(x) (isfinite(x))

