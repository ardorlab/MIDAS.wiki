# First Cycle Core Loading Pattern Optimization with PARCS
A quarter core configuration is used for the reactor model with an octant symmetry for optimization. The fuel assembly inventory consists of five fresh fuel assembly designs ranging from $2.0 \%$ to $3.2 \%$ enrichments creating more than $10^{21}$ possible combinations of loading patterns. The objective is to maximize the cycle length $f_0(x)$ in units of equivalent full power days (EFPD), while meeting constraints on the maximum cycle boron concentration $f_1(x)$ with threshold $a_1=1300$ ppm, the maximum rod power peaking factor $F_q=f_2(x)$ with threshold $a_2=2.1$, and the maximum integrated rod power peaking factor $F_{\Delta H}=f_3(x)$ with threshold $a_3=1.48$. The selected weights for these objectives are $w_0=1.0$, $w_1=1.0$, $w_2=400$, and $w_3=600$, respectively.

<img src="https://github.com/ardorlab/MOF/assets/61293473/df5a38dd-3332-46e0-9a2f-730ffdfdc6e0" width="300" align="center">

The loading patterns are evaluated using the conventional two-step approach employed for PWR neutronics modeling. In the first step the Polaris code is used for the lattice calculations and for generating the macroscopic cross-sections, while in the second step the PARCS code performs the whole-core diffusion calculations. Polaris is a two-dimensional (2D) deterministic neutron transport code from the SCALE 6.2.4 suite. PARCS is a 3D reactor core simulator that is used to solve the steady-state two-group diffusion and perform the macroscopic depletion for the core cycle.

This problem was used in [[1]](#1).

# References
<a id="1">[1]</a> 
G. Delipei, J. Mikouchi-Lopez, P. Rouxelin and J. Hou,
*Reactor Core Loading Pattern Optimization with Reinforcement Learning*,
The International Conference on Mathematics and Computational Methods Applied to Nuclear Science and Engineering (Accepted), 2023.