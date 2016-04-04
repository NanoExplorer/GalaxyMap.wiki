# Welcome to the GalaxyMap wiki!
I'm making this for my own reference and for the reference of anyone who wants to use the code I've put here. This will also be a stepping stone towards the methodology section of the paper we will be publishing. 

I may not get around to documenting older parts of the code such as all of galaxy.py, but I will definitely be documenting the following:
* Survey generation workflow
  1. Survey Selection
  2. Survey Transposition
  3. Survey perturbation
* Velocity correlation workflow

Features indicated with (DOC) will likely be provided with full documentation.

Galaxy.py includes several features:

1. Correlation (runs spatial correlations over a box)
2. Sample settings generation
3. Stats makes plots of the spatial correlations with different estimators and things.
4. Jackknife method for splitting boxes into multiple boxes with less points by randomly choosing which points go into each box.
5. Surveystats looks at a survey file and makes radial density distribution histograms, fitting survey selection functions to them. (DOC)
6. Survey **select**ion uses a survey selection function to make a survey from the huge millennium database. This method uses the GPU for accelerated computations. (DOC)
7. transpose takes in .mil survey files from (6) and makes them into cf2/composite style data files (DOC)
8. vcorr is deprecated in favor of velocityCorrelation.py
9. rawvcorr is nyi due to an unclear definition of the velocity correlation tensor.

Other standalone files, all on this list will be documented:

1. duplicateGalaxiesFix removes galaxies that are in the same position as other galaxies, leaving exactly one galaxy. This operates on millennium csv files.
2. survey_perturb.py takes in a cf2-style data file and adds random perturbations to the distances, modifying the velocities accordingly.
3. velocity_correlation.py is the meat of this project. It takes in cf2-style datafiles and computes the velocity correlations on them, outputting histograms of correlation as a function of correlation length, usually computed over 100 survey files. 