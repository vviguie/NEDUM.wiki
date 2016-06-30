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

### importation of data
`macro=import_data_1_2(param,option,t);
grille=create_grid_PARIS(option);
land=import_coeff_land_PARIS3(grille,param);
poly=import_emploi5_carrebis(grille,param);`  
Imports data for the simulation

`data_courbe=data_polycentrisme_rapide_new2(option.groupe_ville,grille.dist);`  
imports data used only to compare simulation to reality (data not used in the simulation itself)

`carto2=@(x) scatter(grille.coord_horiz,grille.coord_vert,20,x,'.');
carto3=@(x) scatter3(grille.coord_horiz,grille.coord_vert,x,20,x,'.');`  
definition of 2 functions useful to see the results as maps

`t_trafic=[t(1):5:t(length(t))];
trans=charges_temps_polycentrique_PARIS_lvmt_1_6(option,grille,macro,param,poly,t_trafic,'2');`  
Computation of transport generalized cost.

### initial state
`if option.INIT_PERSO
    load(sprintf('Ro_ici%d',param.year_begin))
else
    Ro_ici=0;
end
param.transaction_cost_equilibre=param.transaction_cost2006*indice_notaire(macro,param.annee_equilibre-param.year_begin)./indice_notaire(macro,param.annee_reference-param.year_begin);
etat_initial=NEDUM_statique_polycentrique_clean(t(1),trans,option,land,grille,macro,param,poly,Ro_ici);`  
The simulation itself

`stat_initiales=compute_stat_initiales_polycentrique(trans,land,grille,macro,param,option,etat_initial,t(1));`  
analysis of the simulation
