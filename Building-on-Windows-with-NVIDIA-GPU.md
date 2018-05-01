The following are step-by-step instructions for building the project on Windows with an NVIDIA GPU.

***

1) Install a C compiler. I recommend MinGW for this purpose (instructions are [here](http://www.mingw.org/wiki/Getting_Started)).
2) Install CMake (installers can be found [here](https://cmake.org/download/)).
3) Install NVIDIA OpenCL SDK, this is actually their 'CUDA Toolkit' (instructions can be found [here](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html)). Also ensure that you have the latest drivers for your GPU. _The current `CMakeLists.txt` has not been able to be tested on a Windows NVIDIA system and so may not function as expected. NVIDIA documentation of OpenCL is poor so instructions for making it work without a Windows NVIDIA system to test on is not currently feasible._
4) Build the project.

    1) [Download the source](https://github.com/Xorgon/DEMOranges/archive/master.zip) and unzip it. Alternatively, if git is installed, simply do `git clone https://github.com/Xorgon/DEMOranges`.
    2) Create a directory within the 'DEMOranges' directory called 'cmake-build' (or something similar).
    3) Navigate into the 'cmake-build' directory in command prompt and run `cmake ../`. This creates the CMake build files based on the CMakeLists.txt in the 'DEMOranges' directory.
    4) While in the 'cmake-build' directory run `cmake --build ./ --target <target name>`. `<target name>` can be any target from [this list](https://github.com/Xorgon/DEMOranges/wiki/Targets). I recommend building `run_tests` first to check whether your system is correctly set up.
5) Run the .exe file for whichever target you built.