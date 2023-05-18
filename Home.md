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

### Hyperparameters
PSA as any meta-heuristic optimization algorithm has various hyperparameters that need to be selected by the user. In the MOF implementation of PSA these are the main ones:

+ **Number of single processor SA iterations (L)** - Determines the number of iterations of SA each CPU will run in a single generation. The value of this can be changed in the yaml file for psa problems through the variable "optimization &rarr; population_size".

+ number_of_generations - Determines the number of SA cycles that will be initialized. The value of this can be changed in the sa_ne_512_project.yaml file for psa problems which is in the sample_8 folder. 

+ buffer_length - Determines how many solutions will be stored in the solution buffer. The value of this can be changed in the sa_ne_512_project.yaml file for psa problems which is in the sample_8 folder.

+ initialization parameter (a) - A parameter used to calculate the starting temperature value when starting a psa run. The value of this can be changed in the InitialTemp function in the simulatedAnnealing.py file.

* quality factor (qualityfactor) - A parameter used to adjust the cooling rate of the temperature where decreases to this value  slow the cooling rate, and vice versa. The value of this can be changed in the LAM function in the simulatedAnnealing.py file.

"...the **go to** statement should be abolished..." [[1]](#1).

"test my reference" [[2]](#2).

# Optimization Problems

# References
<a id="1">[1]</a> 
Dijkstra, E. W. (1968). 
Go to statement considered harmful. 
Communications of the ACM, 11(3), 147-148.

<a id="2">[2]</a> 
G. K. Delipei. 
My Thesis. 
Communications of the ACM, 11(3), 147-148.