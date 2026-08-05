Template files allow the user to provide MIDAS with a template input for the code interface to use when  
conducting code executions and evaluating chromosome performances. optimization types and associated   
code interfaces that support template files are shown below 

| Calculation Type  | Code Type | 
| :---------------- | :------: | 
| single_cycle      |   parcs343   | 
| eq_cycle          |   parcs343  | 
| axial_zones       |  parcs343_axial   | 


This functionality enhances user flexibility by giving users the ability to run the optimizations they  
wish even if MIDAS is unable to handle the specific requirements of the code executions. An example  
use case is maximizing shutdown margins. Currently, MIDAS is unable to construct PARCS input files to  
compute shutdown margins, but a template file can be provided instead allowing the user to conduct an  
optimization not natively available in MIDAS. calculation type.

During the optimization, minimal edits are made to the template files and only required changes are made  
which is usually limited to inserting the chromosomes into the into the template. For PARCS inputs, the  
th_fdbk option in the template can be updated in addition to inserting the chromosome. To do this, the  
th_fdbk option should be provided in the YAML file. Some information is used when printing the chromosome  
to the template file including number of assemblies, core width, and core type, but, in most cases,  
information provided in the options_block is ignored when using template files. IT IS UP TO THE USER TO  
ENSURE THAT THE TEMPLATE HAS BEEN SET UP WITHOUT ERRORS. The cross-section pointers in PARCS  
template files are not updated by MIDAS and should be set with this in mind.   

To set up the template file for an optimization the core map which is usually provided under the  
'RAD_CONF' flag in PARCS should be left blank. At least one line should be left between the 'RAD_CONF'  
flag and the next flag in the input.  An example is shown below: 

"""  
GEOM  
...  
&nbsp; RAD_CONF  

&nbsp;  assy_type ...  
"""  

