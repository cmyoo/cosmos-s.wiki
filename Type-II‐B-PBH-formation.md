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
* Check the [files expected to be generated](Compile-and-run-(COSMOS)#files-expected-to-be-generated).
