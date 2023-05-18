Modular Optimization Framework (MOF) is a flexible tool for nuclear engineering optimization problems.

# Architecture
Discuss Architecture 

# Optimization Algorithms

$$ Y=exp(x) $$
## Genetic Algorithm

## Simulated Annealing

## Parallel Simulated Annealing

PSA is a form of SA that was created to address one of SAs weaknesses which is computational efficiency. It does this by utilizing several computer cores to run SA in parallel and drastically reduce the computational time. While PSA is still a form of SA, the algorithm itself has to be modified to support the use of multiple CPUs

![PSAFramework](https://github.com/ardorlab/MOF/assets/99030108/0e3bac93-c401-4c5d-913a-457308584a60)

As it is implemented into MOF, PSA works by following the above workflow. During initialization, the algorithm will create [A] random solutions. It will then store these solutions as the initial buffer and it will use these solutions to create an initial temperature. The algorithm will then run [Np] SA runs in parallel, which run at a constant temperature. The initial solution for each SA run will be selected from the buffer using a probability, and each run will iterate for [L] code evaluations. After each SA run is finished, The solutions that were found by each SA run are evaluated and the buffer is updated. The buffer is updated by adding the best solutions found by each SA run and removing poor solutions which have been outperformed while maintaining a size of [A]. It is at this time that the temperature value, [Ct], is updated. The algorithm then starts another set of [Np] SA runs in parallel with the updated temperature and buffer. This cycle repeats [T] number of times. A total number of code evaluations is T x Np x L. Once the algorithm is complete, the most optimal solution can be found in the MOF optimization track file.

### Equations
The following are equations used in a PSA run

+ Cost / Fitness function - used to evaluate the effectiveness of a given solution. For the sample problems, a fitness function that is determined by the cycle length is used.

$$ c(x) = CL - W_B( \Delta B) -W_{F_{\Delta H}}(\Delta F_{\Delta H})-W_{F_q}(\Delta F_q) $$
 
+ Probability function - within each SA run, the active solution may be selected with a probability. The function that defines this probability is the probability function. 

$$ p = exp\Biggl(\frac{-\Delta c(x)}{Ct}\Biggl) $$

+ SA initial solution - When starting SA runs in parallel, each run is able to select an initial solution from the buffer using a probability. The probability is determined using the following function.

$$ p_a = \frac{exp\Big(\frac{-C_a}{Ct}\Big)}{\sum\limits_{a=1}^A exp\Big(\frac{-C_a}{Ct}\Big)}$$

+ Initial Temperature - At the start of a PSA run, the initial temperature is determined using the following function.

$$ Ct_0 = \alpha \sigma $$

$\alpha$ = initialization parameter 

$\sigma$ = standard deviation of C(x) during initialization 

+ LAM temperature update - After a cycle of parallel SA runs, the temperature is updated using the LAM cooling schedule which uses the following functions.

$$ s_{i+1} = s_i + \lambda\biggl(\frac{1}{\sigma(s_i)}\biggl)\biggl(\frac{1}{s_i^2\sigma^2(s_i)}\biggl)G(\rho(s_i)) $$

$$ G(\rho) = \biggl(\frac{4\rho(1-\rho)^2}{(2-\rho)^2}\biggl) $$

"LAM cooling schedule" [[1]](#1).

### Hyperparameters
PSA as any meta-heuristic optimization algorithm has various hyperparameters that need to be selected by the user. In the MOF implementation of PSA these are the main ones:

+ **Number of single processor SA iterations (L)** - Determines the number of iterations of SA each CPU will run in a single generation. The value of this can be changed in the yaml file for psa problems through the variable "optimization &rarr; population_size".

+ **Number of temperature iterations (T)** - Determines the number of SA cycles that will be initialized. The value of this can be changed in the yaml file for psa problems through the variable "optimization &rarr; number_of_generations".

+ **Buffer size** - Determines how many solutions will be stored in the solution buffer. The value of this can be changed in the yaml file for psa problems through the variable "optimization &rarr; buffer_length".

+ **initialization parameter (a)** - A parameter used to calculate the starting temperature value when starting a psa run. The value of this can be changed in the InitialTemp function in the simulatedAnnealing.py file.

* **quality factor (qualityfactor)** - A parameter used to adjust the cooling rate of the temperature where decreases to this value  slow the cooling rate, and vice versa. The value of this can be changed in the LAM function in the simulatedAnnealing.py file.



# Optimization Problems

# References
<a id="1">[1]</a> 
David J. Kropaczek (2008). 
Concept for Multi-cycle Nuclear Fuel Optimization Based On Parallel Simulated Annealing With Mixing of States
