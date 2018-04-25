Welcome to the DEMOranges Wiki. This contains all of the documentation and information about DEMOranges.

DEMOranges is a Discrete Element Method implementation written in C with OpenCL.
Building and compiling is handled by CMake.

This implementation was created for my Individual Project, the project report can be found [here](https://github.com/Xorgon/IP-Report). The report contains a lot of useful background and mathematics that aren't documented here. If you're interested in how the DEM works then that is the place to look, if you're interested in how the code works then you're in the right place already.

The purpose of this implementation is to achieve a functional DEM implementation for large numbers of particles (10^7) that runs in O(N) time.

#### Why 'DEMOranges'?
My first DEM implementation was in Python, called '[DEMApples](https://github.com/Xorgon/DEMApples)' ("How do you like dem apples?") and DEMOranges seemed like the natural progression.