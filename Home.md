Modular Optimization Framework (MOF) is a flexible tool for nuclear engineering optimization problems.

# Architecture
Discuss Architecture 

# Optimization Algorithms

$$ Y=exp(x) $$
## Genetic Algorithm

## Simulated Annealing

## Parallel Simulated Annealing

PSA is a form of SA that was created to address one of SAs weaknesses which is computational efficiency. It does this by utilizing several computer cores to run SA
![PSAFramework](https://github.com/ardorlab/MOF/assets/99030108/b6cdb2b7-ab76-464f-a1ec-b3fabcb4b65d)
 parallel and drastically reduce the computational time. While PSA is still a form of SA, the algorithm itself has to be modified to support the use of multiple CPUs

<img width="543" alt="PSAFramework" src="https://user-images.githubusercontent.com/99030108/236271342-34dd31dc-55ce-4526-b7f9-4ea5173f16b8.PNG">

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