All of the kernels can be found in the `kernels/` directory. This page explains the structure of the kernels, how they are compiled, and other implementation details.


***
There are three sets of kernels:

- Broad phase collision detection:
    - `assign_particles.cl`
    - `make_pp_collisions.cl`
- Collision resolution:
    - `calculate_pp_collision.cl`
    - `calculate_pw_collision.cl`
- Particle iteration:
    - `iterate_particle.cl`
***
## Broad Phase Collision Detection

Broad phase collision detection is performed with `assign_particles.cl` and `make_pp_collisions.cl`.

`assign_particles.cl` assigns particles to control volumes. It contains two kernels, `assign_particle_count` and `assign_particles`. `assign_particle_count` counts how many particles are in each control volume so that the control volume array can be created with the correct number of particles in each control volume. `assign_particles` then assigns actual particle IDs to the control volume array that is created based on the result of `assign_particle_count`.

The three arrays used are the particle count array, the CV start index array, and the sorted particle array. The particle count array contains a count for how many particles are in each control volume. The CV start index array contains indexes of where each control volume starts in the sorted particle array (-1 if there are no particles in the control volume). The sorted particle array contains a sorted list of particles where control volumes are consecutive. This is only useful in conjunction with the other two arrays.

The arrays used are as represented in this diagram:

![Array structure diagram.](https://xorg.us/a2BeqP.png)

## Collision Resolution

## Particle Iteration