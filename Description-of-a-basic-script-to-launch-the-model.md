Here is a short description of a basic script to launch the model

### Initialization of MATLAB
`clear;
clc;
close all;
tic();
disp ('****************  Modele de ville: ****************');`  
initializes Matlab

`%charge les fonctions
import_files;
%definit le chemin vers les données
pathou;`  
loads functions and data

`%options du code
param=choice_param;
%options du code
option = choice_options;
t=[0:5:50];
param.year_begin=1975;`  
loads parameters, simulation options, simulation starting date (`param.year_begin`) and simylation timespan (variable `t`, in years since the starting date `param.year_begin`)