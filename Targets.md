## This is a list of targets available to build:

### Tests
- `run_tests` - This target runs all unit tests. It is recommended that you run this before trying any other target to ensure your system works as intended.

***

### Simulations
- `particle_ball` - This target compiles the particle ball simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/particle_ball.c).
- `box` - This target compiles the box simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/box.c).
- `tgv_box` - This target compiles the tgv_box simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/tgv_box.c).
- `tgv_periodic` - This target compiles the tgv_periodic simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/tgv_periodic.c).
- `multi_tgv_periodic` - This target compiles the multi_tgv_periodic simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/tgv_periodic.c).
- `hourglass` - This target compiles the hourglass simulation. The source for this simulation is [here](https://github.com/Xorgon/DEMOranges/blob/master/sims/hourglass.c).

***

### Verification Test Cases
- `normal_force` - This target compiles the normal_force verification test case. The source for this case is [here](https://github.com/Xorgon/DEMOranges/tree/master/verification/normal_force).
- `cohesion` - This target compiles the cohesion verification test case. The source for this case is [here](https://github.com/Xorgon/DEMOranges/tree/master/verification/cohesion).
- `friction` - This target compiles the friction verification test case. The source for this case is [here](https://github.com/Xorgon/DEMOranges/tree/master/verification/friction).
- `drag` - This target compiles the drag verification test case. The source for this case is [here](https://github.com/Xorgon/DEMOranges/tree/master/verification/drag).