# fdlibm-deterministic

Cross-platform deterministic IEEE 754 math library based on Sun fdlibm 5.3.

Provides bit-identical results for trigonometric and math functions across Windows (x86/x64), macOS (ARM64/x86_64), and Linux — eliminating floating-point drift caused by platform-specific FPU/SSE/NEON implementations.

## Functions

| Function | Signature |
|---|---|
| `fdlibm_sin` | `double fdlibm_sin(double x)` |
| `fdlibm_cos` | `double fdlibm_cos(double x)` |
| `fdlibm_tan` | `double fdlibm_tan(double x)` |
| `fdlibm_asin` | `double fdlibm_asin(double x)` |
| `fdlibm_acos` | `double fdlibm_acos(double x)` |
| `fdlibm_atan` | `double fdlibm_atan(double x)` |
| `fdlibm_atan2` | `double fdlibm_atan2(double y, double x)` |
| `fdlibm_sinh` | `double fdlibm_sinh(double x)` |
| `fdlibm_cosh` | `double fdlibm_cosh(double x)` |
| `fdlibm_tanh` | `double fdlibm_tanh(double x)` |
| `fdlibm_exp` | `double fdlibm_exp(double x)` |
| `fdlibm_log` | `double fdlibm_log(double x)` |
| `fdlibm_log10` | `double fdlibm_log10(double x)` |
| `fdlibm_pow` | `double fdlibm_pow(double x, double y)` |
| `fdlibm_sqrt` | `double fdlibm_sqrt(double x)` |
| `fdlibm_fabs` | `double fdlibm_fabs(double x)` |
| `fdlibm_floor` | `double fdlibm_floor(double x)` |

## Usage with CMake FetchContent

```cmake
include(FetchContent)

FetchContent_Declare(
    fdlibm
    GIT_REPOSITORY https://github.com/Okladnoj/fdlibm-deterministic.git
    GIT_TAG        main
)

FetchContent_MakeAvailable(fdlibm)

target_link_libraries(your_target PRIVATE fdlibm)
```

Then in your code:
```c
#include "fdlibm_det.h"

double result = fdlibm_sin(1.0);
```

## License

Original fdlibm: Copyright (C) 1993-2004 Sun Microsystems, Inc.  
Permission to use, copy, modify, and distribute this software is freely granted, provided that the above notice is preserved.
