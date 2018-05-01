Running simulations is obviously an important part of this whole project. To facilitate running simulations easily, and without a lot of code repetition, a simulation runner has been developed that takes all of the simulation parameters and runs the simulation. This can be found in `sims/simRunner/`.

The following sections explain how `simRunner` is structured and how it works.

## Program Flow

- Variable declarations
    - All variables must be declared at the beginning of the simulation, many are taken from the input parameters.
    - All of the buffer objects are prefixed with `g` to separate them from their host counterparts.
- Build kernels
    - Kernels are built using the `getKernelWithUtils` utility function from `util/clUtils/`. This builds the kernels with all the necessary kernel utilities.
    - Iterate particles is built by the simulation program and passed into the simulation runner to allow for greater control of how particles are iterated.
- Create control volumes
    - All of the control volume related arrays and buffers are initialized with the required values.
- Create wall collisions
    - There is no broad phase collision detection for walls so all particle-wall collisions are made before running the simulation.
- Create remaining buffers
    - Any buffers not related to control volumes are created here.
- Set kernel arguments
    - All kernel arguments are set, this relates buffers and variables to the relevant kernels.
    - Note that a couple of these have to be reset every loop because the pointers change.
- Log particles and setup data
- Run main simulation loop
- Log particles at end time

## Main Simulation Loop
_To be added._
## Future Improvements

- To make running simulations more straight-forward, and require fewer input arguments, a simulation properties structure could be created that contains all of the simulation properties not already contained in particle structures.
- Currently each simulation must be created in C code and then compiled and run. This isn't necessary since all that the simulation programs do is set parameters, create particles and walls, and then call the `simRunner`. This could be simplified by making a generic simulation program that reads in from a set of files (probably `<sim_tag>.particles`, `<sim_tag>.walls`, and `<sim_tag>.properties`) these would contain all of the parameters to run a simulation and could actually be generated in other ways (e.g. doing setup in Python).