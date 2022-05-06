Keywords are used to insert library-specific code sections into CMake or C++ templates. In both templates the keywords have the form of a comment in the particular language. Keywords marked with `*` are received in the payload from the user and even if a library defines substitution for these keywords it will not be used.

CMake: `#[[keyword]]`

C++: `/*keyword*/`

## List of CMake keywords

`*name` - name of the generated project

`*version` - version of the generated project

`*description` - description of the generated project

`submodules` - if any libraries are included in the project, this will be replaced by code that retrieves included libraries

`libPaths` - `;` separated list of paths to which included libraries will be forked

`libRepos` - `;` separated list of included libraries' repositories

`libReleases` - `;` separated list of included libraries' release names

`definitions` - definitions of included libraries that can be used within CMakelists.txt or C++ files

`setup` - code that is necessary to prepare included libraries for compilation

`*resPath` - directory in which the resources of the project will be located

`*srcPath` - directory in which the source code of the project will be located

`exec` - adds an executable target ([read more](https://cmake.org/cmake/help/latest/command/add_executable.html))

`compile_options` - define compile options for the target ([read more](https://cmake.org/cmake/help/latest/command/target_compile_options.html))

`linkLibs` - links included libraries ([read more](https://cmake.org/cmake/help/latest/command/target_link_libraries.html))

## List of C++ keywords

`*name` - name of the generated project

`*srcPath` - directory in which the source code of the project will be located

`include` - includes file in the `main.cpp`

`init` - code section to initialize a library before the update loop starts

`update` - code section ran on each frame while the application is running