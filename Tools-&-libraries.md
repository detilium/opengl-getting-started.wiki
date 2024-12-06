# GLFW
GLFW is a library, written in C, specifically targeted at OpenGL. GLFW gives us the bare necessities required for rendering goodies to the screen. It allows us to create an OpenGL context, define window parameters, and handle user input, which is plenty enough for our purposes.

GLFW can be compiled from source, but pre-compiled binaries and header files are available for download.

GLFW is avilable for downloaded from their website at https://www.glfw.org/download.html.

Other popular libraries are:
- GLUT
- SDL
- SFML

# CMake
CMake is a tool that can generate project/solution files of the user's choice (e.g. Visual Studio, Code::Blocks, Eclipse) from a collection of source code files using pre-defined CMake scripts. This allows us to generate a Visual Studio project file from GLFW's source package which we can use to compile the library.

CMake can either be run in the CLI or via their GUI.

CMake is available for download from their website at https://cmake.org/download/.

# GLAD
GLAD is an [open source](https://github.com/Dav1dde/glad) library that manages all that cumbersome work we talked about. GLAD has a slightly different configuration setup than most common open source libraries. GLAD uses a web service where we can tell GLAD for which version of OpenGL we'd like to define and load all relevant OpenGL functions according to that version.

GLAD is available for download from the web service at http://glad.dav1d.de/.

# Assimp
Assimp (_also known as Open Asset import Library_) is a library that helps to load 3D models from a variety of formats (_.fbx, .obj, etc._). Assimp supports up to 40 different model file formats. All supported formats can be seen in the [documentation](https://assimp-docs.readthedocs.io/en/latest/about/introduction.html). It is recommended to [build Assimp from source](https://assimp-docs.readthedocs.io/en/latest/about/quickstart.html#building-the-library-from-scratch) using CMake.

Assimp source is available for download from their repo at https://github.com/assimp/assimp.

