## Folders and files
The code works as a library. Various scripts and functions are called by a main file (e.g. "[script_essai](Description of a basic script to launch the model)") so that the model can run.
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
### General organization
The grid is stored in an _horizontal vector_. Each variable which is described per gridcell is also an horizontal vector (e.g. population density in each gridcell).

The job centers are stored in a _vertical vector_ and each variable described per job center is also stored as a vertical vector (e.g. number of jobs per job center).

A variable with is described _per job center_ and _per grid cell_ (e.g. number of people commuting from each gridcell to each job center) is therefore stored as a matrix.

Time evolution is described over the third dimension.

### Variable list
Most variables in a simulation are stored within [structures](http://fr.mathworks.com/help/matlab/structures.html). Here is a list of the main ones.

* **param** parameters of the simulation (e.g. utility function coefficients etc.)
* **option** options of the simulation (choice of solver etc.)
* **macro** external data used to run a simulation: population, income etc.
 * import "passe_france.txt" where `carbu_carbu`, `carbu_orange` are related to vehicle and transit, respectively.
 * import "SCENARIA-PARIS1new.txt"
 * import "notaires_france.txt"
* **grille** the simulation grid. Define distance `grille.dist` from each node to center city.
 * import "grill.txt"
* **land** everything related to land use 
 * import "grill.txt","121_et_aleas_paris.txt"
* **poly** everything related to job locations
 * import "emploi.txt",load "'data_lvmt2.mat"
* **data_courbe** data used to draw graphs (not used in a simulation, just to compare a simulation to actual data)
* **trans** everything related to transport
 * import "emploi.txt"
* **etat_initial** result of a static simulation
 * `etat_initial.rent1` rents in the city (in €/m2/year)
 * `etat_initial.hous1` flat size at each location (in m2)
 * `etat_initial.housing1` Floor-area-ratio of buildings (in m2/km2)
 * `etat_initial.people1` population density (in number of households/km2)
 * `etat_initial.people_travaille` number of households living in each gridcell and working in each job center (this is a matrix)
* **stat_initiales**

