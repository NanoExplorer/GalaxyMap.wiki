# Usage of the Velocity Correlation methods.

The velocity correlation program (TURBOSPEED edition) needs only one real argument: the settings file. The settings file contains all the information needed to make correlations. 

The Main version requires additional arguments specifying which part of the computation to do. Everything must happen in this order:

1. compute
2. histogram
3. any of stats, standBackStats, etc.

Both versions also have an option to notify you when the program completes (or crashes). This information is provided on the email notifications page. 

##The Settings File:

The settings file is kind of nasty, as indicated by the bug report in the issues section, but it is the simplest way from a programming standpoint. I am currently only seeing myself as a user for this program, and it works for me so far. (If you are using this, please let me know!) Here goes:

Everything is in a JSON file. At the top level it's one huge dictionary, which needs the following keys/values:

1. dr: size of bin in Mpc/h [1]
2. input_file: file name of input data file (cf2-style) [2] [3]
3. min_r: midpoint of closest bin [1]
4. numpoints: number of bins, size dr, starting at midpoint min_r [1]
5. max_distance: a redundant number that reminds you that all dr/minr/numpoints combinations need to have the same distance for the right edge of the farthest bin. This also equals min_r-dr/2 + numpoints*dr.
6. output_file_name: file name of the output data file [2] [4]
7. step_type: only "lin" is currently being maintained. [5]
8. many: boolean, determines whether there are several input files. see footnotes [3],[4]
9. many_squared: boolean, determines whether there are several types of input files. see footnotes [1],[2]
10. num_files: the number of files to use when "many" is true
11. offset: starting index for num_files. Usually 0
12. binunits: either "km/s" or "mpc/h". If many^2 is true you can use an array of both.
13. readable_name: The title of any plots output by the program [2]

##Footnotes and remarks:

[1] These are arrays when many_squared is true. All [1] marked attributes must have the same length, because the nth element of each array specifies the nth distances scheme.

[2] When many_squared is true, these need to be arrays. All [2] marked attributes must have the same length, because the nth element of each array specifies the file scheme, input, output, and plot title.

[3] When many is true, an input_file must contain one "{}" in the string so that the Python formatting engine can insert a file index there.

[4] When many is true, an output_file must contain **three** "{}"s. The first is the file index from the input file (which will be equal to "" when doing macro stats). The second is the bin width, and the third is the units.

[5] if you want, "log" is also supported, but you'll have to dig around to figure out how it works. I haven't used it since I transitioned the code from spatial correlations to velocity correlations.
