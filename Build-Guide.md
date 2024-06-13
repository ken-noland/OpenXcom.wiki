> **_NOTE:_** If you've worked with other forks of OpenXcom, then it is worth noting that previous support for Visual Studio Project files, Makefiles, and other build systems has been discontinued in favor of a unified CMake build system. This is necessary because CMake now grabs the necessary dependencies from their source repositories rather than bundling them in a binary zip file, with the exception of SDL, because, well, SDL hasn't been ripped out yet. See our plans in the roadmap for when that change is expected to come.

### Prerequisites

Ensure you have the following installed:

- CMake (version 3.12 or higher)
- C++ Compiler (GCC, Clang, MSVC, etc.) with support for C++20
- SDL libraries: SDL1.2, SDL_mixer1.2, SDL_gfx1.2, SDL_image1.2

(SDL libraries are available from here)

### Clone the Repository

```sh
git clone https://github.com/ken-noland/OpenXcom.git
cd OpenXcom
```

### Configure the Build

Create a build directory and configure the project using CMake:

```sh
mkdir build
cd build
cmake ..
```

### Build the Project

Compile the project with:

```sh
cmake --build .
```
### Running the Game

After building, the executable will be in the build directory. You can run the game directly from there:

```sh
./OpenXcom
```

### Additional Configuration

Make sure to place the necessary game data files in the correct directories as outlined in the repository's documentation.
Notes

 * For Windows, ensure your environment variables are set correctly for the SDL libraries.
 * Consult the repository's README and other documentation for further details on dependencies and configuration options.

For more detailed information, visit the [OpenXcom Lua repository](https://github.com/ken-noland/OpenXcom).