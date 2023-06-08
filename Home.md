Modular Optimization Framework (MOF) is a flexible tool for nuclear engineering optimization problems.

The optimization of nuclear engineering problems typically involves maximizing/minimizing some quantity while meeting safety related constraints. The constraint maximization problem can be described in general through the following equation, where $f_0(x)$ is the maximization quantity, $f_i(x)$ is the quantity on which the $i^{th}$ constraint is applied with threshold $\alpha_i$.

$$ \begin{aligned}
    \mathrm{max.} \quad & f_0(x) \\
    \mathrm{s.t.} \quad & f_i(x)\leq a_i, \quad i=1, \dots m 
\end{aligned} $$

The minimization problem can be easily transposed to a maximization problem and thus this definition covers both cases. This is a general definition that can be adapted for some specific nuclear engineering optimization problem. We will provide an example for the first cycle core loading pattern optimization. In this example, the decision variable $x \in \mathcal{X}^d$ is a complete loading pattern that includes $d$ fuel assemblies $x=[x_1, \dots x_d]$ that represent the whole reactor core. For a typical four-loop PWR, $d=193$ if no symmetry is assumed. If an octant symmetry is assumed then it can be reduced to $d=31$. Each loading pattern can take values from the discrete set $\mathcal{X}^d$ that depends on the available inventory of fresh fuel assembly designs. For an inventory of $p$ fuel assembly designs, the total number of combinations that provide unique loading patterns is $p^d$. The function to be maximized is $f_0: \mathcal{X}^d \rightarrow \mathcal{R}$ and a typical example is the energy production or the cycle length. The constraints that need to be met are represented by the functions $f_i: \mathcal{X}^d \rightarrow \mathcal{R}$ and some examples are the feedback coefficients, power peaking factors, and maximum boron concentration. Such optimization problem that involves multiple objectives (maximization/minimization and constraints) is usually treated through a fitness functions that maps the desired objectives into one effective quantity. The fitness function can have any functional form but the most widely used is a linear combination of the objectives with weights $w_i$ for each objective as defined in the following equation. The $max$ operator adds a penalization for every constraint that is not satisfied of which the value depends on the degree of violation. 

$$
    \mathrm{max.} \quad  f(x) = w_0 f_0(x) - \sum^{m}_i w_i \, \mathrm{max}(0, f_i(x)-a_i)
$$

These definitions will be used throughout this document to present the various aspects of MOF and its optimization algorithms.

# Architecture
Discuss Architecture 

# Optimization Problems

## First Cycle Core Loading Pattern Optimization with PARCS
A quarter core configuration is used for the reactor model with an octant symmetry for optimization. The fuel assembly inventory consists of five fresh fuel assembly designs ranging from $2.0 \%$ to $3.2 \%$ enrichments creating more than $10^{21}$ possible combinations of loading patterns. The objective is to maximize the cycle length $f_0(x)$ in units of equivalent full power days (EFPD), while meeting constraints on the maximum cycle boron concentration $f_1(x)$ with threshold $a_1=1300$ ppm, the maximum rod power peaking factor $F_q=f_2(x)$ with threshold $a_2=2.1$, and the maximum integrated rod power peaking factor $F_{\Delta H}=f_3(x)$ with threshold $a_3=1.48$. The selected weights for these objectives are $w_0=1.0$, $w_1=1.0$, $w_2=400$, and $w_3=600$, respectively.

The loading patterns are evaluated using the conventional two-step approach employed for PWR neutronics modeling. In the first step the Polaris code is used for the lattice calculations and for generating the macroscopic cross-sections, while in the second step the PARCS code performs the whole-core diffusion calculations. Polaris is a two-dimensional (2D) deterministic neutron transport code from the SCALE 6.2.4 suite. PARCS is a 3D reactor core simulator that is used to solve the steady-state two-group diffusion and perform the macroscopic depletion for the core cycle.


# References
<a id="1">[1]</a> 
David J. Kropaczek (2008). 
Concept for Multi-cycle Nuclear Fuel Optimization Based On Parallel Simulated Annealing With Mixing of States
