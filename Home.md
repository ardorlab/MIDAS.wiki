# MIDAS

The Modularly Integrated Design Assistance Suite (MIDAS) is a robust optimization tool for solving nuclear  
engineering optimization problems. It was first conceived in 2018 for LWR fuel lattice optimization. Afterward,  
it grew in both optimization approaches and application space as it as it expanded to PWR loading pattern  
optimization problems. It adopted its current name, MIDAS, and has since been continuously developed, with  
new techniques and applications added regularly. Currently, it supports optimizations for LWR fuel lattices  
and core designs. The optimization suite has several algorithms currently available including traditional meta  
heuristic, and machine learning techniques. MIDAS can interface with widely used reactor design tools, such as  
PARCS and Polaris, and due to the modular design of the code new interfaces can be easily implemented. More  
information about MIDAS and its applications can be found in our references.

# MIDAS Flowchart and Architecture

MIDAS aims at allowing a flexible management of optimization algorithms, optimization problems and codes.  
All classes in MIDAS are modular allowing for easy implementation of new optimization algorithms and  
applications.

<!-- ![mof](https://github.com/ardorlab/MOF/assets/61293473/9b537c25-4377-47f5-a927-2054c1a2da8d) -->
<img src="https://github.com/user-attachments/assets/75294057-8af6-4704-b7f4-e84280f22997" width="500">

# Definitions (this is to be removed and added to the user manual)

The optimization of nuclear engineering problems typically involves maximizing/minimizing some quantity while meeting safety related constraints. The constraint maximization problem can be described in general through the following equation, where $f_0(x)$ is the maximization quantity, $f_i(x)$ is the quantity on which the $i^{th}$ constraint is applied with threshold $\alpha_i$.

$$ \begin{aligned}
    \mathrm{max.} \quad & f_0(x) \\
    \mathrm{s.t.} \quad & f_i(x)\leq a_i, \quad i=1, \dots m 
\end{aligned} $$

The minimization problem can be easily transposed to a maximization problem and thus this definition covers both cases. This is a general definition that can be adapted for some specific nuclear engineering optimization problem. We will provide an example for the first cycle core loading pattern optimization. In this example, the decision variable $x \in \mathcal{X}^d$ is a complete loading pattern that includes $d$ fuel assemblies $x=[x_1, \dots x_d]$ that represent the whole reactor core. For a typical four-loop PWR, $d=193$ if no symmetry is assumed. If an octant symmetry is assumed then it can be reduced to $d=31$. Each loading pattern can take values from the discrete set $\mathcal{X}^d$ that depends on the available inventory of fresh fuel assembly designs. For an inventory of $p$ fuel assembly designs, the total number of combinations that provide unique loading patterns is $p^d$. The function to be maximized is $f_0: \mathcal{X}^d \rightarrow \mathcal{R}$ and a typical example is the energy production or the cycle length. The constraints that need to be met are represented by the functions $f_i: \mathcal{X}^d \rightarrow \mathcal{R}$ and some examples are the feedback coefficients, power peaking factors, and maximum boron concentration. Such optimization problem that involves multiple objectives (maximization/minimization and constraints) is usually treated through a fitness functions that maps the desired objectives into one effective quantity. The fitness function can have any functional form but the most widely used is a linear combination of the objectives with weights $w_i$ for each objective as defined in the following equation. The $max$ operator adds a penalization for every constraint that is not satisfied of which the value depends on the degree of violation. 

$$
    \mathrm{max.} \quad  f(x) = w_0 f_0(x) - \sum^{m}_i w_i \, \mathrm{max}(0, f_i(x)-a_i)
$$

These definitions will be used throughout this wiki to present the various aspects of MOF and its optimization algorithms.


# References
<a id="1">[1]</a> 
B. Andersen, G. Delipei, D. Kropaczek, and J. Hou,
*MOF: A Modular Framework for Rapid Application of Optimization Methodologies to General Engineering Design Problems*,
arXiv:2204.00141, 2022

<a id="2">[2]</a> 
G. Delipei, J. Mikouchi-Lopez, P. Rouxelin and J. Hou,
*Reactor Core Loading Pattern Optimization with Reinforcement Learning*,
The International Conference on Mathematics and Computational Methods Applied to Nuclear Science and Engineering (Accepted), 2023.

<a id="3">[3]</a> 
J Mikouchi-Lopez, G Delipei and J Hou,
*Development and evaluation of parallel simulated annealing algorithm for reactor core optimization problems*,
Nuclear Science and Technology Open Research, 2024.

<a id="4">[4]</a> 
J C. Luque-Gutierrez, J Mikouchi-Lopez and J Hou,
*Investigation on Dimension Reduction Techniques for Visualization of Reactor Core Design Space*,
American Nuclear Society Advances in Nuclear Fuel Management conference (accepted), 2025.

<a id="5">[5]</a> 
J Mikouchi-Lopez, J C. Luque-Gutierrez, M Edney and J Hou,
*A Parametric Study of Genetic Algorithm using IPWR Core Design*,
American Nuclear Society Advances in Nuclear Fuel Management conference (accepted), 2025.

<a id="6">[6]</a> 
B Andersen, 
*Development and assessment of multi-objective optimization utilizing genetic algorithms for nuclear fuel assembly design*,
M.S. thesis, North Carolina State University, Department of Nuclear Engineering, 2018.
