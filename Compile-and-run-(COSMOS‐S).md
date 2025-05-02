### Structure 
* Main file: 
  * "cosmos_s.cpp"

* Header file:  
  * "cosmos_s.h": main header file

* Definitions: 
  * "cosmos_s_bssn.cpp": calculation of r.h.s of evolution equations and flux terms 
  * "cosmos_s_initial.cpp": initial conditions and settings 
  * "cosmos_s_output.cpp": output functions 
  * "cosmos_s_boundary.cpp": boundary conditions 
  * "cosmos_s_ipol.cpp": interpolation functions with Lagrange interpolation 
  * "cosmos_s_fluid.cpp": functions for fluid treatment 
  * "cosmos_s_fmr.cpp": higher layer treatment for the mesh refinement 

* Makefile:  
  * "makefile"

* Parameter files: 
  * "par_ini.d": main parameter setting 
  * "par_fmr.d": mesh-refinement parameter setting 

### Compile and run

* Compile: make \
     Choose a compiler by changing the makefile.

* OpenMP: export OMP_NUM_THREADS=# \
     Set the number of threads you use.

* Execute:  ./cosmos_s

### Files expected to be generated
* "out_jkz.dat": Variables on $z$-axis (radial coordinate) as functions of $z$
* "out_const.dat": Time evolution of constraint violations
* "out_horizon_xx.dat": Time evolution of the horizon radius on the xx-th layer
* "out_all.dat": Data file that can be used as an initial data file to continue the time evolution
* (Only for examples) "out_diff.dat": The differences from the expected values listed in "exp_jkz.dat". 

