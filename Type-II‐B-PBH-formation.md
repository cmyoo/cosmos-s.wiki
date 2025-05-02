Here we will only describe how to perform test calculations and how to check them. \
We will not go into the details of the setup here, so please refer to the following PDF file in the source directory: [typeIIB.pdf](https://github.com/user-attachments/files/19772514/typeIIB.pdf). \

### Additional initial data file
* "ini_all.dat": the data file describing the system around $t=25L$. \
  In the default setting, the time evolution starts from the data given by the data file "ini all.dat". 

### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code and move to the "cosmos/source/typeIIB" directory.
3. (If needed) Appropriately rewrite the "makefile". 
4. Compile it by "make". 
5. (If needed) Set the number of threads you use by "export OMP_NUM_THREADS=\#". 
6. Run it by "./cosmos_s". 

### How to check the result
* Check the [files expected to be generated](Compile-and-run-(COSMOS‐S)#files-expected-to-be-generated).

* Check the contents of the file "out_diff.dat". \
  The values show the differences from the expected values listed in "exp_jkz.dat". \
  The values are expected to be less than $\sim 10^{-10}$. \
  (Most of the values are expected to be at a level of machine precision. \
  But values of constraint violations, such as "ham", "hamn", "nM_z", and "M_z", may be slightly larger due to cancellation errors). 

* Run the code from the initial condition described in [typeIIB.pdf](https://github.com/user-attachments/files/19772514/typeIIB.pdf), and check the horizon trajectories (Fig. 2 in [typeIIB.pdf](https://github.com/user-attachments/files/19772514/typeIIB.pdf)). 
  * Change the parameter "maximum step of the main loop" in "par_ini.d" to a sufficiently large number. /
  * Set the value of the line indicated by “0:no continue 1:continue” to 0. 
  * Run and wait for a while (it would take some time). 
  * Plot the horizon trajectory. \
   The gnuplot command is the following: \
`set style line 1 linetype 1 linewidth 3.00 ` \
`set style line 2 linetype 2 linewidth 3.00 ` \
`plot "out_horizon_00.dat" ind 0 usi 2:1 ti "past-trapping" with l ls 1,\` \
`"out_horizon_00.dat" ind 0 usi 4:1 ti "" with l ls 1,\` \
`"out_horizon_00.dat" ind 0 usi 6:1 ti "" with l ls 1,\` \
`"out_horizon_00.dat" ind 0 usi 8:1 ti "" with l ls 1,\` \
`"out_horizon_00.dat" ind 0 usi 10:1 ti "" with l ls 1,\` \
`"out_horizon_00.dat" ind 0 usi 12:1 ti "future-trapping" with l ls 2,\` \
`"out_horizon_00.dat" ind 0 usi 14:1 ti "" with l ls 2,\` \
`"out_horizon_00.dat" ind 0 usi 16:1 ti "" with l ls 2,\` \
`"out_horizon_00.dat" ind 0 usi 18:1 ti "" with l ls 2`  