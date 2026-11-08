This page documents the currently explored design for centralizing the effort of building, linking, and configurating the native stack for PSDK. More specifically the core target is cross-compiling static libraries to be linked together in a native single binary.

This document contains proposals as well as unresolved questions. Feel free to challenge

> [!WARNING]
> The content of this file is work-in-progress. If you wish to commment some decision please use the following template and/or notify it on discord
```md
> [!NOTE]
> Author: Batman
> Whatever you have to say

```

## The needs
Needs are sorted by priority: P0 is mandatory, PN+1 is less important than PN, all PN must be completed before making sure PN+1 are to be completed

### P0 Avoid knowledge duplication
C/C++ buid systems are notoriously bad. To configure, compile, link, bridge, download or use a specific library, especially when cross-compiling you might need some custom configuration
- C/C++ standard
- compilation & link flags
- compile definitions
- dependances transitivity (how does A knows that B needs C)
- bash, cmake, make or whatever plumbing configuration/tweaking

This is hard to maintain, even for experienced developers. If spread around multiple repos and maintainers, it's impossible to handle.

All the custom logic should, as much a possible, be centralised in the appropriate place and documented.

### P0 Avoid method discrepancy
CMake is considered for this project (see below). As C++ it comes with the issue that there are a dozens way to do the same thing, and a lot of legacy code uses old deprecated idioms.

In order for the design to work and to be maintainable by most people, the idioms that are to be repeated are to be tested and most importantly documented in this space.

### P0 Compiling from source
We must be able to build dependencies from source, when applicable.
If some low-level dependencies are direclty provided by the toolchain (ex: OpenAL for switch), we must not impose to compile from sources either.

Building from sources is helpful for:
- cross-library optimisation without heavy LTO
- debugging
- fast development iteration

The source (upstream/fork) and version (commit hash/tag/branch) of each source should be easily overridable by the user, wherever in the stack (IE: from the top-repo as from LiteRGSS2 we must be able to override LiteCGSS source the same way).

### P0 Using precompiled libraries
Because some dependencies are provided precompiled by the toolchain, and some dependencies are really long to build (hurting the iteration speed), we must be able to use some dependencies from precompiled library.

Both usecase must be supported:
- Using a locally installed (from toolchain or system) lib
- Downloading this lib from an URL (likely built from CI)

### P0 Require minimal configuration
The repo should requiring minimal configuration besides:
- CMake
- The appropriate toolchain
- Common build tools

All of these should be documented clearly.

## Design proposal
This section state the proposals for the implementation. They should states the reasons, considerations and possible pitfalls as well as leftover questions

### CMake
CMake is awful, the syntax is a nightmare, and examples on how to "badly" do something are to be found everywhere.

However it has become an industry standard. Most C/C++ library provide CMake support. And it provides all the functionality need for such a project:
- Good multi-toolchain support with Toolchain files
- FetchContent for including dependency source-tree in the super source-tree (when supported)
- ExternalProject for configuring/building non-cmake compatible projects
- `SET_DEPENDENCY_PROVIDER` to deal with version conflict of transitives dependencies

The decision is therefore to use CMake for the super-build system

> [!IMPORTANT]
> This means every project-owned native dependency in the stack will require some degree of CMake configuration. Rakefile can call the CMake code by itself to provide backward Rake compatibility



