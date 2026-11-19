# Prebuilt Clang toolchain for the `jst` build system

A toolchain definition using prebuilt Clang for building.

## How to use this Repository

To import `toolchain` to your repository, add the following code to the *imports
section* of your `repos.in.json` and run `jst lock` to generate the final
repository lock-file

```jsonc
"imports": [
  {
    "source": "git",
    "branch": "clang-amd64-gnu/v18.1.8",
    "url": "https://github.com/jst-build/toolchains-cc",
    "repos": [{"alias": "toolchain"}]
  },
  // ...
],
```

## General Configuration

In addition to the [system toolchain configuration](https://github.com/jst-build/toolchains-cc/blob/system/README.md#general-configuration),
the prebuilt Clang toolchain supports the following configuration variables:

|Variable|Description|Default Value|
|-|-|-:|
| `TOOLCHAIN_CONFIG["USE_LIBCXX"]` | Use LLVM's libc++ | `false` |
| `TOOLCHAIN_CONFIG["STATIC_RUNTIME"]` | Link the C/C++ run-time libraries statically | `false` |

**Example:** Compiling using LLVM's libc++ and linking all run-time libraries
statically:

``` json
{
  "TOOLCHAIN_CONFIG": {
    "USE_LIBCXX": true,
    "STATIC_RUNTIME": true
  }
}
```

With `USE_LIBCXX`, libc++ and libc++abi are taken from the Clang
installation: as prebuilt shared libraries (with their SONAME symlinks, and
libunwind), or, with `STATIC_RUNTIME`, as prebuilt static libraries. Without
`USE_LIBCXX`, the system's libstdc++ is used. With `STATIC_RUNTIME`, libgcc
(and libstdc++) of the system are linked statically as well.
