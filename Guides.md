# External Dependencies 📦

## Darwin

- `SDL2*` libraries seemed to not contain any linker directory when installed via homebrew. I suggest installing `.dmg` framework releases from official [GitHub `libsdl` repos](https://github.com/libsdl-org/SDL/releases). There appeared to issues with popular installed libraries such as `ffmpeg` which didn't would impact sourcing libraries files and so I needed to uninstall these and only add the `.framework` releases to `/Library/Frameworks` which I add as a search pattern.
- `SPDLOG` could be installed directly with homebrew with no known issues.

# Build 🧱 

This project uses CMake for generating makefiles. For a general starting point in CMake see [here](https://cmake.org/cmake/help/latest/guide/tutorial.html).

```
cd game
cmake -H. -DCMAKE_BUILD_TYPE=<Debug,Release>
```
