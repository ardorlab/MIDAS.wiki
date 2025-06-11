# Introduction 

**As of 6/10/2025, the manual is valid only for the 'devel' branch of MIDAS**

Settings provided as strings are automatically converted to lowercase and whitespaces will be changed to   
underscores by the MIDAS input parser. For example, if the optimizer setting is set to "Genetic Algorithm",  
MIDAS will interpret it as 'genetic_algorithm'. This behavior is designed to enhance user flexibility   
when constructing YAML input files. In this manual, setting options will be given in the format MIDAS   
interprets for clarity and to avoid confusion.

# **General Block**
The 'General' block  provides information regarding the type of optimization to be conducted, file handling,  
and data post processing.  

## _Optimizer_
The optimizer option specifies the optimization method.  

**-Options-**  
>genetic_algorithm  
>bayesian_optimization 

**-Default-**  
>genetic_algorithm 

**-Notes-**  
>Different optimizers require specific input settings in the "optimization" block.

**-Input Example-**  
>general:  
>&nbsp; optimizer: genetic_algorithm

## _Code\_Type_
The code type option specifies which code MIDAS will interface with during an optimization.  

**-Options-**  
>parcs342  
>parcs343  
>nuscale_database  
>trace50p5  
>polaris624

**-Default-**  
>parcs343

**-Notes-**  
>The code type determines the nature of the optimization problem based on the capabilities of the code  
>selected. For example, parcs343 can only handle loading patterns, so the problem must a be loading pattern  
>optimization.

**-Input Example-**
>general:  
>&nbsp; code_type: parcs343


# **Optimization Block** 

# **Algorithm Block** 

# **Assembly Options Block**

# **Decision Variables Block ** 

# **Code Data Block **