The code works as a library. Various scripts and functions are called by a main file (e.g. "script_essai") so that the model can run.

## Folders and files
### main folder
* script_essai : an example of a script which enables to run the model
* import_files : stores the link to the code
* pathou : stores the link to the data
* choice_options : various options (e.g. solver choices etc.)
* choice_param : parameters for the simulation (e.g. utility function coefficients)

### "preprocessing" folder
Contains scripts to import data

### "functions" folder
Contains support functions

### "implementation" folder
Contains scripts used to run the simulation

### "postprocesing" folder
Contains scripts used to analyze the simulation results.

### "ZZ_external" folder
Contains scripts not written for the project.

## Variables
Most variables in a simulation are stored within [structures](http://fr.mathworks.com/help/matlab/structures.html). Here is a list of the main ones.

* param parameters of the simulation (e.g. utility function coefficients etc.)
* option options of the simulation (choice of solver etc.)
* macro external data used to run a simulation: population, income etc.
* grille
* land 
* poly
* data_courbe
* trans

