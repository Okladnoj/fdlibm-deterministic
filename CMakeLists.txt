cmake_minimum_required(VERSION 3.14)
project(fdlibm LANGUAGES C)

add_library(fdlibm STATIC
    fdlibm_det.c
    e_acos.c
    e_asin.c
    e_atan2.c
    e_rem_pio2.c
    e_sqrt.c
    k_cos.c
    k_rem_pio2.c
    k_sin.c
    k_tan.c
)

target_include_directories(fdlibm PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
