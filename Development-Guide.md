# Adding Problem Modules 

Code developers may want to add new problem modules to expand MIDAS capabilities and allow it to optimize the problem they desire. Given the modular nature of MIDAS, the only requirement of new modules is that the inputs and outputs are consistent. Despite this, for easier implementation of new modules, it is recommended that the modules have a primary function named 'evaluate' that all secondary functions are called from. 

The input to every problem module is a single solution object (note that the problem module is called using the multiprocessing library) as well as the input object which contains all input values from the yaml file. The solution object contains many attributes unique to the problem solution including a name and the chromosome. MIDAS assumes that all functions required to evaluate the performance of the input chromosome are performed in the problem module. This includes constructing input files for external codes, running external codes, and post processing values from the the external codes. parcs343.py is a good point of reference to see how these functions can be performed. 

The output of every problem module is the same solution object which has been updated to contain the deign objectives (called parameters internally) which are needed to perform the optimization. Old problem modules required that objectives had names matching the objectives defined in the yaml file, this has since been changed so that any name can be used but a 'output_index' must be provided which designates that parameter of specified index is used in the optimization. levy_func.py is a good point of reference to see how this is done in practice. 


# Adding Algorithm Modules