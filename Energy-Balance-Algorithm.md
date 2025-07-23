MiGRIDS Lite has two main parts of its algorithm, the spinning reserve calculations and the generator time shifting. The time shifting refers to the support a storage system can give to generators, allowing bigger generators to "time shift" their on time.  The spinning reserve calculations are dependent on the load and the resource, along with the spinning reserve [operational parameters](Operational-Parameters), which are multipliers.

All of these calculations are for each hourly timestep.

# Spinning Reserve Capacity
## 1. Initial calculated values
   * Possible resource import directly to load: $possible \\_ resource \\_ import = minimum(load, ~ resource)$
   * Load spinning reserve capacity needed: $load \\_ src = src \\_ multiplier * load$
      * by default, the $src \\_ multiplier$ is 0.1 or 10%.
   * Diesel load spinning reserve capacity needed: $diesel \\_ src \\_ required = load \\_ src - storage \\_ discharge \\_ capacity$
      * if there is no battery, $storage \\_ discharge \\_ capacity$ is 0 and load spinning reserve and diesel spinning reserve are equal.
   * Naive diesel usage before minimum operating load requirements: $dummy \\_ diesel = load - wind$
      
## 2. Capacity and spinning reserve limited diesel outputs
   * Diesel capacity required: $diesel \\_ cap \\_ required = maximum(diesel \\_ src \\_ required, ~ dummy \\_ diesel * resource \\_ src \\_ multiplier)$
      * by default, the $resource \\_ src \\_ multiplier$ is 1 or 100%, so it covers all of the resource
   * SRC limited diesel output: $src \\_ diesel \\_ output = maximum(diesel \\_ minimum \\_ operating \\_ load, ~ dummy \\_ diesel)$
   * SRC limited resource to load: $src \\_ resource \\_ to \\_ load = load - src \\_ diesel \\_ output$
   * SRC limited resource curtailed: $resource \\_ curtailed = resource - src \\_ resource \\_ to \\_ load$

# Generator Time Shifting