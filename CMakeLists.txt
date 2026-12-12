cmake_minimum_required(VERSION 3.22)
project(my_utility_mod LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT ANDROID OR NOT ANDROID_ABI STREQUAL "arm64-v8a")
    message(FATAL_ERROR "Build with the Android NDK toolchain and ANDROID_ABI=arm64-v8a")
endif()

# Must match the preloader inside your launcher. This is the submodule commit of
# LeviLaunchroid v1.7.3. Do NOT change to 0.2.2: its ModMenu structs have a
# different memory layout and can crash the game.
include(FetchContent)
FetchContent_Declare(
    preloader_android
    GIT_REPOSITORY https://github.com/LiteLDev/preloader-android.git
    GIT_TAG cc08b40a31471d3e2dedb267f5f17b28da2b0604
)
FetchContent_MakeAvailable(preloader_android)

add_library(my_utility_mod SHARED src/mod/MyMod.cpp)
target_compile_options(my_utility_mod PRIVATE -Wall -Wextra -fvisibility=hidden)
# libpreloader.so is provided by the launcher; we link to it but never package it.
target_link_libraries(my_utility_mod PRIVATE preloader log)
target_link_options(my_utility_mod PRIVATE -Wl,--no-undefined -Wl,-z,max-page-size=16384)
