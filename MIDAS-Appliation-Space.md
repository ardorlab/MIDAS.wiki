# Single Cycle Fresh Fuel LWR

These optimizations include the distribution of fresh fuel assemblies across a LWR core that is operated for a single cycle. The core contains only fresh fuel with no cycle-to-cycle dependence making the optimization comparatively easier than other optimization types, but the number of possible moves is still very large making the problem challenging. During these optimizations, MIDAS selects from a set of fresh fuel assemblies defined by the user to with the goal of meeting user defined objectives. Over the optimization process, the loading patterns are perturbed by the respective algorithm in search of high performing solutions. Users may impose design limitations on the solutions such as maximum number of assembly instances or they may restrict the valid locations for the different fuel type. Common LWR design constraints are natively available through the parcs343 module which can be used to evaluate the effectiveness of a loading pattern. These can include cycle length, boron concentration, peaking factors, and fuel costs. 

MIDAS can natively handle common core symmetries to reduce the design space and constrain the solutions to loading patterns resembling standard practices. MIDAS is able to keep track of the number of assembly instances with core symmetries through multiplicity maps which are stored internally allowing MIDAS to keep track of full core values while continuing to optimize on higher symmetries. The figure below shows the full, quarter, and octant core symmetries for a 157 assembly PWR that MIDAS is able to optimize over. It also shows the multiplicity maps that MIDAS uses for each symmetry type.

<p align="center">
  <img alt="157_pwr" src="https://github.com/user-attachments/assets/d9fae4be-776a-4bed-9ee4-bd019f504d02" width="850">
</p>

# Equilibrium Cycle LWR

# Lattice Physics 

# Categorical (devel)

# Numerical (devel)
