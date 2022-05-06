The OpenGL project generation is split into two parts; CMakeLists.txt and C++ files generation. Both processes utilize templates located in `[data/](https://github.com/drgy/glub/tree/main/data)` directory. Project generation replaces [keywords](https://github.com/drgy/glub/wiki/Keywords) with predefined code snippets in these templates.

## Keyword substitution order

Keywords in the templates are replaced in a well-defined order based on which category they belong to. The order of substitution is as follows:

- Payload keywords - received in the payload of a request from the user.
- Default keywords - default values for keywords in case no library will replace them, defined in [data/default/](https://github.com/drgy/glub/tree/main/data/default)
- Generated keywords - used only in CMake for generating values of following keywords: `libPaths`, `libRepos`, `libReleases`, `linkLibs` and `definitions`
- Library defined keywords - defined in data of specific libraries

Except for payload keywords the substitution of a keyword will continue for all the categories. This can be used if keyword should only add a code snippet which will be later extended by a keyword from another category. This is used for example in the `linkLibs` keyword, in which the [default](https://github.com/drgy/glub/blob/main/data/default/linkLibs_raw.txt) keyword will replace it with a code snippet ending with `#[[linkLibs]]` which will be later replaced with a generated keyword code snippet.

## Keyword definitions

Default and library defined keywords will be replaced by contents of specific files. Code snippets for CMake keywords are located in `*.txt` files, C++ code snippets in `*.cpp` files and source code that should be included as individual file in the project is in `*.h` files. Default CMake files can also end with `*_raw.txt`, this definition will be used if no library is included in the project.

## Library versions

Libraries might change the way they are compiled over the time, glub allows to define different code snippets for various versions of a library. Each library contains folders with different versions, always the closest lower or equal version definitions are used for
the substitution. If a library would contain definitions for versions `1.0.0`, `1.2.0` and `2.0.0`; and the user requests project generation with particular library version `1.9.9`, definitions in folder `1.2.0` will be used. Sometimes the libraries do not have releases or the release name is in format that is way too different from semver specification, the proposed versioning does not work. In this case the definitions can be put inside folder `0.0.0` which will be used for substitution, no matter the version.