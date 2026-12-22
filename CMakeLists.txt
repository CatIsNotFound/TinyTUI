cmake_minimum_required(VERSION 3.14)
project(TinyTUI)

set(CMAKE_CXX_STANDARD 11)

option(TINY_TUI_USE_SRC     "" OFF)
option(TINY_TUI_BUILD_TEST  "" ON)
option(TINY_TUI_BUILD_DEMO  "" ON)

if (NOT USE_TINY_SRC)
    find_package(Tiny REQUIRED)
else ()
    include(FetchContent)
    FetchContent_Declare(
            Tiny
            GIT_REPOSITORY https://github.com/CatIsNotFound/Tiny.cpp.git
            GIT_TAG        main
            GIT_SHALLOW    true
    )
    set(TINY_BUILD_TEST OFF)
    set(TINY_BUILD_DEMO OFF)
    set(TINY_DOCS       OFF)

    FetchContent_MakeAvailable(Tiny)
endif ()

set(SOURCE_FILES_LIST
        src/TinyTUI.hpp
        src/TinyTUI.cpp

)


add_library(TinyTUI STATIC
        ${SOURCE_FILES_LIST}
)
