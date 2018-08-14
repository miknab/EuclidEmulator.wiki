# General
## Parameter ranges
For the emulation of the boost, the cosmological parameters have to be
within the following ranges:

0.0217 <= &#969;<sub>b</sub>    <= 0.0233<br/>
0.1326 <= &#969;<sub>m</sub>    <= 0.1526<br/>
0.9345 <= n<sub>s</sub>     <= 0.9965<br/>
0.6251 <= h       <= 0.7211<br/>
-1.250 <= w<sub>0</sub>     <= -0.750<br/>
0.7684 <= &#963;<sub>8</sub> <= 0.8614<br/>

The redshift has to be 10<sup>-15</sup> <= z <= 5.

Input values outside this range will produce an error. Notice that these parameter ranges do *not* define the same parameter space as the one used to construct the emulator (reported in Knabenhans et al. 2018) but a smaller one. The reason for this is that emulation near the boundaries of the construction parameter space might not lead to accurate results.

Notice that also z=0 will lead to an error (but setting z to a very small value like 1e-15 does the job). This will be fixed in the future.


# Python wrapper _e2py_
# Command line interface (CLI)
An executable called "ee" will be created. To run the executable type 

./ee <&#969;<sub>b</sub>> <&#969;<sub>m</sub>> <n<sub>s</sub>> \<h\> <w<sub>0</sub>> <&#963;<sub>8</sub>> \<z\>

where the seven parameter correspond to the five standard &#923;CDM parameters, the DE equation of state parameter w<sub>0</sub> and redshift z. The first column of the produced output corresponds to the k-mode values at which the boost factor (given in the second column) is measured.

WE URGE EVERYONE TO READ AT LEAST THE SECTION ABOUT PITFALLS (see below).