This page documents the currently explored design for centralizing the effort of building, linking, and configurating the native stack for PSDK. More specifically the core target is cross-compiling static libraries to be linked together in a native single binary.

This document contains proposals as well as unresolved questions. Feel free to challenge

> [!WARNING]
> The content of this file is work-in-progress. If you wish to commment some decision please use the following template and/or notify it on discord
```md
> [!NOTE]
> Author: Batman
> Whatever you have to say

```

# The needs
Needs are sorted by priority: P0 is mandatory, PN+1 is less important than PN, all PN must be completed before making sure PN+1 are to be completed

## P0 Avoid knowledge duplication
C/C++ buid systems are notoriously bad. To configure, compile, link, bridge, download or use a specific library, especially when cross-compiling you might need some custom configuration
- C/C++ standard
- compilation & link flags
- compile definitions
- dependances transitivity (how does A knows that B needs C)
- bash, cmake, make or whatever plumbing configuration/tweaking

This is hard to maintain, even for experienced developers. If spread around multiple repos and maintainers, it's impossible to handle.

All the custom logic should, as much a possible, be centralised in the appropriate place and documented.

## P0 Avoid method discrepancy
CMake is considered for this project (see below). As C++ it comes with the issue that there are a dozens way to do the same thing, and a lot of legacy code uses old deprecated idioms.

In order for the design to work and to be maintainable by most people, the idioms that are to be repeated are to be tested and most importantly documented in this space.

## P0 Compiling from source
We must be able to build dependencies from source, when applicable.
If some low-level dependencies are direclty provided by the toolchain (ex: OpenAL for switch), we must not impose to compile from sources either.

Building from sources is helpful for:
- cross-library optimisation without heavy LTO
- debugging
- fast development iteration

The source (upstream/fork) and version (commit hash/tag/branch) of each source should be easily overridable by the user, wherever in the stack (IE: from the top-repo as from LiteRGSS2 we must be able to override LiteCGSS source the same way).

## P0 Using precompiled libraries
Because some dependencies are provided precompiled by the toolchain, and some dependencies are really long to build (hurting the iteration speed), we must be able to use some dependencies from precompiled library.

Both usecase must be supported:
- Using a locally installed (from toolchain or system) lib
- Downloading this lib from an URL (likely built from CI)

## P0 Require minimal configuration
The repo should requiring minimal configuration besides:
- CMake
- The appropriate toolchain
- Common build tools

All of these should be documented clearly.

## P0 Keep Rake workflow available
Until now, most users of the project would build the native dependences using Rake.

Although all repos must transition to proper CMake support, there should be Rake support
that should call the underlying CMake configuration.

The way Rake calls & configure CMake, as well as the way it transitively enable
CMake configuration should unified and documented

## P1 Package all shared libraries
The super-build should allow an user to build all the shared libraries for desktop,
and make them all available easily in a single folder.

> [!NOTE] 
> All platforms might not all have the same priority. Maybe Windows & Linux are P1
> but MacOS is P2 ?

## P2 Merge LiteCGSS and LiteRGSS2 repositories
LiteCGSS has historically been in a separate repository in case some outside users
would like to use it for something else than LiteRGSS2.

In practice this is not really the case, and it results in having two repositories
to handle although LiteRGSS2 is merely a ruby binding on top of LiteCGSS.

These two libraries could be merged into a single repository.

## P3 Merge all ruby implementation under the same repository
We currently have three sources for the MRI.
- `ruby-for-android`: Android/iOS (/MacOS ?)
- `ruby`: vanilla linux/windows
- `switch-ruby`: switch port

Ideally it would be interesting to merge these if possible.

> [!IMPORTANT]
> This might represent a somewhat significant challenge to get right and maintain as the switch port contains
> lots of patch for the source code, which will require some rebase and refacto work
> whenever the ruby version is bumped.

# Design proposal
This section state the proposals for the implementation. They should states the reasons, considerations and possible pitfalls as well as leftover questions

## CMake
CMake is awful, the syntax is a nightmare, and examples on how to "badly" do something are to be found everywhere.

However it has become an industry standard. Most C/C++ library provide CMake support. And it provides all the functionality need for such a project:
- Good multi-toolchain support with Toolchain files
- `FetchContent` for including dependency source-tree in the super source-tree (when supported)
- `ExternalProject` for configuring/building non-cmake compatible projects
- `SET_DEPENDENCY_PROVIDER` to deal with version conflict of transitives dependencies

The decision is therefore to use CMake for the super-build system.

> [!IMPORTANT]
> This means every project-owned native dependency in the stack will require some degree of CMake configuration. Rakefile can call the CMake code by itself to provide backward Rake compatibility

## Shared logic
In order to avoid method discrepancy and repeting ourselves, we might want to declare some helper in a another base repository, that can be included from any repo in the stack. This would be a separate repo from the super-build, which only define basic blocks, cmake helpers, macro and functions.

## How to technically fetch and use a dependency
Either in the super-build repo or in the dependencies repo, we should declare dependencies the same way.

CMake supports different ways of declaring dependencies:
- `find_package`
- git submodule + `add_subdirectory`
- `FetchContent`
- `ExternalProject` + `IMPORTED` library

We want our dependencies to be declared as cmake "targets". These are objects with properties (flags, standard, include path, archive location, link dependencies...).
These properties propagates and solve the A -> B -> C problem where A needs to know that B needs C. If these are properly configured targets, there is no need for such plumbing.

### Build from source
In order to:
- build from source
- have properly configured CMake targets

#### When the source has CMake support
We want to use `FetchContent` for that. It internally clones the repo and add it to the source tree with `add_subdirectory`. Therefore the newly defined targets are available in the source tree, and they can share their dependency as well (transitives dependencies).

In the case of an internally managed repo, it is the responsibility of the repo to be compatible with FetchContent.

#### When the source does not have CMake support
We have to use `ExternalProject` to build the library, then we can create an "imported" target with `add_library(Foo IMPORTED ...)`.

If the repo is internally managed, this should be done in the repo itself, exposing a `CMakeLists.txt` that can then be included with `FetchContent` in order to be transparent for the users

If the repo is externally managed, we need an adaptative layer. This should be done in a repo that any dependency in the stack must be able to include in order to have a single source-of-truth.

### Link from precompiled toolchain/system lib
In this case, the library is already compiled and present on your machine. You "just" need the plumbing to find the files and make them into CMake targets.

If the lib is already configured for CMake, it should come with a `lib/cmake/Foo/FooConfig.cmake` file, allowing to use `find_package` on it and exporting the library as a target.

If the lib doesn't already ships with a CMake configuration, we need to write an adaptative layer ourselves. This should be done in a repo that any dependency in the stack must be able to include in order to have a single source-of-truth. (If it were to be done in the super-build repo, we would have cyclic dependency).

### Link from precompiled downloaded lib
This case should mostly concerns internally managed dependency, such as ruby, that we want to avoid rebuilding from source all the time.

For these, we should configure these repo to make sure to ship a `FooConfig.cmake`

In the event of a precompiled library to download that does not ship with a CMake config, we could need to write an adaptative layer using `add_library(Foo IMPORTED ...)`.

## How to actually declare a dependency
We cannot rely on a single one of these technics, because they serve different purpose.

Using cache variables, we can switch between different behavior:

```cmake
if(SB_MODE_Foo STREQUAL "source")
  # build from source
  # configured with
  # - SB_SOURCE_URL_Foo  # contains the url of the repo
  # - SB_SOURCE_TAG_Foo  # contains the commit hash/branch/tag
elseif(SB_MODE_Foo STREQUAL "sysroot")
  # use precompiled system/sysroot library
  # This should have been preconfigured on a base repo
elseif(SM_MODE_Foo STREQUAL "tarball")
  # download from source, expect a compiled lib with a CMake config
  # configured with
  # - SB_TARBALL_URL_Foo    # contains the url of the tarball
  # - SB_TARBALL_HASH_Foo   # contains the hash for integrity
endif()
```

This would likely be defined in a shared cmake function/macro that is to be included in every repo of the stack that we own.

### How to configure
With the above CMake variables we can already control how every dependency should be included.

`SB_MODE_Foo` controls how `Foo` is to be fetched, and then a helper function actually fetch it accordingly:
```cmake
FetchNativeDependency(Foo)  # Reads SB_MODE_Foo
```

An open question is how should the developer:
1. Define the default behavior
2. Override the default behavior when needed

#### Default behavior
A common cmake idiom is to have a `cmake/deps/Foo.cmake` which defines the default value internally, and then call `FetchNativeDependency`. It would look something like this:

`CMakeLists.txt`
```cmake
list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake)

include(deps/Foo)
```

`cmake/deps/Foo.cmake`
```cmake
if (ANDROID)
  DeclareDefaultNativeDependency(Foo
    MODE "source"
    SOURCE_URL "https://bar/foo.git"
    SOURCE_TAG 0f90309409409530945054903
  )
else()
  DeclareDefaultNativeDependency(Foo
    MODE "tarball"
    TARBALL_URL "https://bar/foo.tgz"
    TARBALL_HASH "ABCD"
  )
endif()

FetchNativeDependency(Foo)
```

#### How to override
In `cmake/deps/Foo.cmake` the code should only define `*_Foo` variables if not already defined. Such as if the developer declares manually, these would override the default behavior.

This can be done in pure CMake fashion at configure time:
```
cmake -B build -DSB_MODE_Foo="tarball" -DSB_TARBALL_URL_Foo="https://bar/foo.tgz" -DSB_TARBALL_HASH_Foo="ABCD"
```

Passing countless flags to CMake can be a hassle. CMake has JSON support, so we could consider looking for a `dependency_override.json` file and override the variables from this file. This is likely a P1 though

> [!IMPORTANT]
> In CMake variables are sensible to the scope, so overriding from the super-build would override for every dependency below. This is intentional in the design.

### Dealing with duplicated dependency
The "diamond problem" of dependency. In our tree we are dependent of both A & B, which are both dependent on C, but their default value on the commit we fetch are pinning two different version of C. Which one should be picked ?

First, we cannot try to generate the same target (C) twice. This will cause an error. So we need a way to prevent that, a common idiom is simply to check if the target already exists:
```cmake
if (NOT TARGET Foo)
  FetchNativeDependency(Foo)
endif()
```

But it then creates an order-issue: whatever dependency is load first defines which version of C is used. If the second one uses a incompatible version, it can become a bug hard to catch.
This is a very common issue with C/C++ dependencies trees, since the language does not comes with proper dependency management.

A proposal would be to try and detect if the default configuration is being overriden, then
- If the configuration is overriden, it overrides all configuration of C anyway, so no mismatch possible. It's the developer responsibility to check if its compatible when overriding.
- If the configuration being used is the default, when defining the target we define a new set of CACHE variable to indicate which version was picked. Then if another dependency wants that same target, it can check if the default values matches or not. If not, it raises an error. **This however forces to bump all dependencies at once.**

> [!NOTE]
> Author: maxmarsc
> We could try to go even further and force all dependencies to declare a version number, and use some semver logic to deduce which version to use. But this is a whole other topic, way more complicated, and definitely not P0

## Forks vs. Patches
Because we need to port many part of the stack to new platform, we need to adapt the code. There are several options:
1. Contribute to the upstream repo
2. Create a fork
3. Store a series of patch

For repositories that are owned by the project, options 1. and 2. are prefered. This makes it easier to track down the evolution, more suited to consequent changes if required, and easier to maintain.

For repositories outside of the project, a series of patch is sometimes simpler to handle. However these should not "invade" the super-build repo, nor the repo of the dependency needing the outside dependency. Prefer writing an adaptative layer, that could live in the helper repo.

### How to gate code between platforms
To gate code between platforms, the common practice is to use, with care and caution, `#if defined` primitives:
```cpp
#if defined(SWITCH)
  // Switch stuff
#elif defined(ANDROID)
  // Android stuff
#else
  // Vanilla stuff
#endif
```

If possible, focus on writing portable code instead of relying on these.

## Having different toolchains
The prefered way to cross-compile for a specific target should be to have the appropriate toolchain installed and a corresponding CMake Toolchain file, which defines all the required variable for you once and for all.

You pass a Toolchain file to CMake at configure time:
```bash
cmake -B build -DCMAKE_TOOLCHAIN_FILE="DevkitA64Libnx.cmake" .
```

You should not rely on env variables such as `CC` / `CXX`, such are usually deprecated, and some projects have the nasty habit to either ignore it or override it for everyone.

The toolchain file is needed at every level of the stack, we have two choices:
1. Duplicate the file in every repo. Not very practical, and contradicts some of the earlier state goals, but these are "small" files, that are not meant to evolve on a regular basis.
2. Put it in the "helper" repo. However the toolchain file needs to be accessible before calling CMake, so it would likely end-up being a submodule of each repo

> [!NOTE]
> Author: maxmarsc
> I'd personnaly rather go with cloning the toolchain everywhere, but I'm fine with both

# The technical spec & structure
Here is the organisation proposal for P0 (before merging any repo)

*Ruby and SFML are not repos of their own, just different repos defining the same targets*
```mermaid
flowchart LR
  subgraph Ruby ["Ruby <br> exposes target Ruby::ruby"]
    switch-ruby
    ruby-everywhere
    ruby-desktop
  end
  subgraph SFML ["SFML <br> exposes targets sfml-graphics, sfml-system..."]
    SFML-Desktop
    SFML-opengl-es2
  end
  NativeStackBase["NativeStackBase <br> expose per-arch adaptive layers <br> expose cmake helpers"]
  SFMLAudio["SFMLAudio-ruby"]
  SFML --> |GLES only| NativeStackBase
  Ruby --> NativeStackBase
  SFMLAudio --> NativeStackBase
  SFMLAudio --> Ruby
  SFMLAudio --> SFML
  LiteCGSS --> SFML
  LiteCGSS --> NativeStackBase
  LiteRGSS2 --> Ruby
  LiteRGSS2 --> LiteCGSS
  LiteRGSS2 --> NativeStackBase
  tracy-ruby --> Ruby
  Embedded-ruby-vm --> Ruby
  NativeStackBuilder --> NativeStackBase
  NativeStackBuilder --> Ruby
  NativeStackBuilder --> LiteRGSS2
  NativeStackBuilder --> SFMLAudio
  NativeStackBuilder --> Embedded-ruby-vm
  NativeStackBuilder --> tracy-ruby
```

## CMake
All projets should require CMake >= 3.28

### Styling & formating
All project should use [`cmake-format`](https://github.com/cheshirekow/cmake_format) to automatically format their cmake files to
provide style consistency. They should provide basic instructions on how to install
`cmake-format`/`cmake-lang`.

Ideally they should refer to a unified wiki page on how to install, use and configure,
including the IDE support.

The following configuration is suggested, it is opened to suggestions.

`.cmake-format.py`
```py
with section("format"):
    # If an argument group contains more than this many sub-groups (parg or kwarg
    # groups) then force it to a vertical layout.
    max_subgroups_hwrap = 2

    # If a positional argument group contains more than this many arguments, then
    # force it to a vertical layout.
    max_pargs_hwrap = 4

    # If a statement is wrapped to more than one line, than dangle the closing
    # parenthesis on its own line.
    dangle_parens = True

    # A list of command names which should always be wrapped
    always_wrap = [
        "target_compile_definitions",
        "target_compile_options",
        "target_link_libraries",
        "target_link_directories",
        "target_include_directories",
        "set_target_properties",
        "add_library",
        "add_executable",
        "ExternalProject_Add",
    ]
```

**Every repo must contains this configuration file and styling might be enforced in CI checks.**

### Hygiene
A guide should be written for non-regular CMake users. It should contains two categories
1. Basics on modern CMake usage guide and hygiene recommendations
2. Specifics to the project: which helpers to use, when, how. When to use FetchContent vs ExternalProject...

These guides should be easily available to both users and agents through the README of each project

> [!IMPORTANT]
> Wiki pages are good candidates for such pages, but we should make sure agents can access these

*Several parts of this document might end up in these guides*


## The `NativeStackBase` helper repo
This repo would provide two important parts

- Helpers functions for the native stack:
  - A `DeclareDefaultNativeDependency(Foo ...)` call that defines the default values for the dependency, and checks for version conflict with previous default definitions
  - A `FetchNativeDependency(Foo)` function that reads either the default values or override values and fetches the dependency accordingly
- Adaptive layers for base dependencies (e.g. openAL, openGL)
  - Default configuration values (that can be overridden by the user if needed)
    - `cmake/deps/base/openAL.cmake`: for dependency shared by all archs
    - `cmake/deps/base/switch/libnx.cmake`: for dependencies restricted to a specific arch
  - `find_package` custom modules for the above sysroot default base dependencies
    - `cmake/modules/switch/FindGLES.cmake`
    - `cmake/modules/android/FindGLES.cmake`
    - Possibly unified `cmake/modules/FindGLES.cmake` module for multiple platforms if the implementation is compatible ?

> [!IMPORTANT]
> It is important to respect a different layout for dependencies coming from the
> base/repo (`cmake/deps/base/foo.cmake` / `cmake/deps/bar.cmake`). This way
> the reader can easily understand if the dependency declaration is handled by
> the base repo or the project repo.

### How to use
Any other CMake repo should access these helpers by a `FetchContent` command

```cmake
# ########################################################################
# NativeStackBase - helpers and base dependencies
# ########################################################################
include(FetchContent)
FetchContent_Declare(
  NativeStackBase
  GIT_REPOSITORY https://github.com/PokemonWorkshop/NativeStackBase.git
  # at least during development, targeting main until stable
  GIT_TAG main
  GIT_SHALLOW ON
)
FetchContent_MakeAvailable(NativeStackBase)
```

*See the following section on how to actually declare dependencies*

## Dependency management
Context: `Foo` depends on `Bar` which depends on `Baz`

### Declaration
#### Base dependency
When the dependency is defined in the `NativeStackBase` repo, the project must simply
include the base repo cmake module:

```cmake
# Base repo already adding its folder to the CMAKE_MODULE_PATH
include(deps/base/Bar)
```

If some dependency is only require on some architecture, it must include them conditionnaly
```cmake
if(ANDROID)
  include(deps/base/android/Bar)
endif()
```

#### Regular dependency
`Foo` must have a `cmake/deps/Bar.cmake` module which states the source of the dependency.

`cmake/deps/Bar.cmake`
```cmake
if (ANDROID)
  DeclareDefaultNativeDependency(Bar
    MODE "sysroot"
  )
elif(SWITCH)
  DeclareDefaultNativeDependency(Bar
    MODE "source"
    SOURCE_URL "https://pouet/bar.git"
    SOURCE_TAG 0f90309409409530945054903
  )
else()
  DeclareDefaultNativeDependency(Bar
    MODE "tarball"
    TARBALL_URL "https://pouet/bar.tgz"
    TARBALL_HASH "ABCD"
  )
endif()

FetchNativeDependency(Bar)
```

In its root `CMakeLists.txt` it must first tell where to find the modules, and then
include it:

`CMakeLists.txt`
```cmake
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")
include(deps/Bar)
```

### Usage
In the file where `Foo` is defined, it should link the required targets defined in `Bar` using `target_link_libraries`:

```cmake
target_link_libraries(Foo PRIVATE Bar::bar1 Bar::bar2)
```

> [!NOTE]
> This is how you get proper dependency transitivity with CMake targets. If `Bar` itself is properly configured
> with its dependencies, `Foo` will automatically link them as well.

### Targets conventions
A common idiom when defining CMake targets (library/binaries), is to expose these
from a namespace, which helps understand where there were defined. Even if the project
defines a single target.

The following naming pattern should be followed: `<Project>::<Library>`

*ex: in LiteCGSS's repo*
```cmake
add_library(LiteCGSS::LiteCGSS_engine ALIAS LiteCGSS_engine)
```

A repository should always clearly states in its README which targets it defines so that
users does not have to dig through the build system files.

## The `NativeStackBuilder` repo

> [!NOTE]
> TODO: explain the main repo simple skeleton

## P1 Relocatable install configuration

> [!NOTE]
> TODO: how to configure relocatable installs for all owned projects and how to make sure base dependencies correctly configures their install as well
