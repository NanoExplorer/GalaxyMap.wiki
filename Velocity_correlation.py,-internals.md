# Internal Structure of Velocity Correlation Python file

This overview should be mostly correct for all versions of the program. The biggest difference is between the MAIN and TURBOSPEED branches' versions, which deals with the saving of data between steps. 

The Original version of the program (on MAIN) had you specify whether you wanted to compute correlations, do the histograms, plot, or do the macrostats routine. Then it would do what you said, loading temp files from disk and writing the next step of temp files to disk. 

The TURBOSPEED version doesn't give you many options. It automatically computes, and histograms, then it writes down all the info you need to make a plot, but doesn't actually make the plots. Making the plots should be super-easy (load data.npy, grab rows, slap into plot() function). This method does not use temp files, which means that if it explodes you've lost everything. At this point it shouldn't be exploding, but the original method is probably better for use during the debug cycle.

##Detailed Description of internal components and procedures

SCRIPT BODY

1. get arguments (settings and which operations to do) from user
2. run main()


main()

1. takes in arguments
2. assigns args to variables
3. handles many and many squared settings (This could be a place to improve - the current method is ugly)
4. do this FOR EACH file-scheme (as in set of files and drs etc)
    1. Make bins
    2. Get a list of infiles
    3. Get a list of histogram temp files
    4. COMPUTE 
    5. compute input file hashes and then HISTOGRAM
    6. compute histogram file hashes then PLOT
    7. do MACROSTATS

COMPUTE

1. Computes correlations
2. Loads data
3. determines units
4. calls the correlation function to do the dirty work
    1. does a KD query
    2. LOTS OF MATH
    3. saves results in plotData_***HASH***.npy

HISTOGRAM

1. Loads in a correlation file
2. uses SingleHistogram to do the dirty work for each distance scheme (usually only bin width really changes)
    1. Gets data into usable form
    2. runs np histogram on EvErYtHiNg
    3. calculates useful numbers (because histograms do the ugly sums for the correlation functions)
        * What I mean is that psi1 = A_HUGE_SUM / ANOTHER_HUGE_SUM
        * Histograms make the huge sums, and then after that we can divide.
    4. calculates Psi_par and Psi_perp using the psione, 2, a, and b, data.
    5. saves everything as writeOut = histogramFiles from the main function


STATS
 
* just writes plots to pdf files.


STANDBACK_STATS

1. ONLY WORKS FOR SIMULATED DATA
2. load in all data from the histogram function.
3. put it in a HUGGGEEEEE array
4. average, standard deviation, and contours
5. Make lots of pretty plots! Also write out the calculated information to an npy file.
