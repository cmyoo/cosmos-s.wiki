Here we will only describe how to perform test calculations and how to check them. \
We will not go into the details of the setup here, so please refer to the following PDF file in the source directory.: [adiabatic_spherical_s.pdf](https://github.com/user-attachments/files/19771507/adiabatic_spherical_s.pdf). 

### Additional initial data file
* "ini_all.dat": the data file describing the system soon after the horizon formation. \
  In the default setting, the time evolution starts from the data given by the data file "ini_all.dat". 

### How to compile and run
1. Check if your computer meets the [required system environments](Required-system-environments).
2. Download the source code and move to the "cosmos-s/source/adiabatic_spherical_s" directory.
3. (If needed) Appropriately rewrite the "makefile". 
4. Compile it by "make". 
5. (If needed) Set the number of threads you use by "export OMP_NUM_THREADS=\#". 
6. Run it by "./cosmos_s". 

### How to check the result
* Check the [files expected to be generated](Compile-and-run-(COSMOS - S)#files-expected-to-be-generated).

* Check the contents of the file "out_diff.dat". \
  The values show the differences from the expected values listed in "exp_jkz.dat". \
  The values are expected to be less than $\sim 10^{-10}$. \
  (Most of the values are expected to be at a level of machine precision. \
  But values of constraint violations, such as "ham", "hamn", "nM_z", and "M_z", may be slightly larger due to cancellation errors). 

* Plot the lapse function as a function of $z$ by using the 1st and 2nd columns in "out_jkz.dat". \
The gnuplot command is the following. \
`plot \` \
`"out_jkz.dat" ind 0 usi 1:2 ti "lowest layer" with l,\` \
`"out_jkz.dat" ind 1 usi 1:2 ti "1st FMR layer" with l,\` \
`"out_jkz.dat" ind 2 usi 1:2 ti "2nd FMR layer" with l` \
Then one can find the following result: \
![image](https://github.com/user-attachments/assets/9d21af98-688e-4589-94ce-36162e4be027)
