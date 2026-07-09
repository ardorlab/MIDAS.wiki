# Genetic Algorithm (GA)
GA is an optimization algorithm based on the process of natural selection and the survival of the fittest. GA works by encoding a solution to a problem into a 'chromosome' which is a list of the attributes being optimized, and each attribute is known as a 'gene'. By encoding a number of solutions, GA can create more optimal solutions by iterating through a process of *Evaluation*, *Selection* and *Reproduction*. Note that a set of chromosomes is a 'population' and each iteration of the optimization is a 'generation'. 

During the evaluation step, the algorithm will evaluate the performance of each chromosome through the fitness function. The fitness function is a mathematical function taking into account each of the optimization objectives which is used to compute the scalar fitness value. The fitness value is then used to represent the performance of a chromosome, i.e., how good the chromosome is.

Selection follows evaluation and is the method of pairing chromosome together for reproduction. Many different selection methods exist, all of which rely on the fitness value of each chromosome. The most common method is the tournament method where two chromosome are randomly selected from the population of chromosomes. From these two, the chromosome with a higher fitness value is selected to be a 'parent'. This process is then repeated with the remaining chromosomes to select the second parent. This particular method leans towards paring high performing chromosomes together as parents while also enabling chromosome of different performances to mix. MIDAS contains a number of different selection methods each with unique ways of handling exploration and exploitation.

Once the parent pairs are found, reproduction can occur. During reproduction, the parent chromosomes are mixed to create 'children' which will contain attributes of both parents. Like selection, many different reproduction methods occur which are typically referred to as 'crossover' methods. A popular crossover method is the uniform crossover which sequentially compares the parents chromosomes one gene at a time. When comparing the genes, if two genes at the same location in chromosome are found to be different, then they have a chance to be swapped between the two chromosomes. This chance depends on the user defined crossover rate. After comparing the parent chromosomes and swapping genes, there are now two unique chromosomes which are distinct from the parents and are called 'children'. After all of the children are created, the children become the parents of the next generation and the cycle repeats.

By repeating evaluation, selection, and reproduction over many generations, there is an evolutionary push causing the overall performance of the chromosomes to improve. This process enables GA to create and identify optimal solutions to a problem.
  
A flow chart of GA is shown below.  
<p align="center">
  <img alt="GA" src="https://github.com/user-attachments/assets/e378f22b-1d63-4af4-b035-cc39fde12b90" width="350">
</p>

# Bayesian Optimization (BO)
BO is a machine learning based optimization method which leverages a surrogate model to explore the design space of the optimization problem and identify high performance solutions. In particular BO samples the design space to generate data and train a surrogate model. A sampling criterion known as the 'acquisition function' is then optimized to create a new set of samples which are evaluated and added to the training data. After sufficient iterations, the surrogate model becomes accurate enough that the acquisition function can reliably guide sampling toward high-performing regions of the design space.

The MIDAS implementation employs the Gaussian Process machine learning technique as the surrogate model used during the optimization. A number of acquisition functions are available to users, and the gradient based optimization technique L-BFGS-B is used to sample the new evaluation points. MIDAS employs an encoding/decoding scheme to represent discrete categorical solution spaces as continuous spaces allowing the algorithm to optimize over all kinds of optimization problems. 

A flow chart of BO is shown below.  
<p align="center">
  <img alt="BO" src="https://github.com/user-attachments/assets/6cafabb2-6641-4c0d-9e4f-26430b3fca28" width="350">
</p>






# Simulated Annealing (SA) 
future work

# Parallel Simulated Annealing (PSA)
future work 

# Gradient Descent (GD) (devel)
future work 

# Tabu Search (TS) (devel)
future work 

# Reinforcement Learning (RL) (devel)
future work
