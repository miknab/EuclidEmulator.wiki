## General
EuclidEmulator is meant to be easy to use and to provide certain flexibility. Hence both, a python package and a command line interface are provided as the first one is very convenient to use while the CLI might be easier to include into bigger pipelines. Another reason to use the CLI could be that you prefer to work with CAMB instead of CLASS (the _e2py_ package sofar only supports CLASS).

Below it described in detail how to work with each of these tools.

The underlying model used to construct this emulator is the six parameter model consisting of the dark energy equation of state parameter _w_<sub>0</sub> and the five standard &Lambda;CDM parameters being the baryonic energy density _&Omega;_<sub>b</sub>_h_<sup>2</sup>=&omega;<sub>b</sub>, the total matter energy density _&Omega;_<sub>m</sub>_h_<sup>2</sup>=_&omega;<sub>m</sub>, the spectral index _n_<sub>s</sub>, the Hubble parameter _h_ and the variance of the density fluctuation field _&sigma;_<sub>8</sub> which for the power spectrum is a normalization constant.

### Parameter ranges
Irrespective of whether you use EuclidEmulator via the python package _e2py_ or the CLI, there is a fixed range for each cosmological parameter that has to be obeyed. For the emulation of the boost, the cosmological parameters have to be within the following ranges:

0.0217 <= _&omega;_<sub>b</sub>    <= 0.0233<br/>
0.1326 <= _&omega;_<sub>m</sub>    <= 0.1526<br/>
0.9345 <= _n_<sub>s</sub>     <= 0.9965<br/>
0.6251 <= _h_       <= 0.7211<br/>
-1.250 <= _w_<sub>0</sub>     <= -0.750<br/>
0.7684 <= _&sigma;_<sub>8</sub> <= 0.8614<br/>

The redshift has to be 0 <= _z_ <= 5.

Input values outside this range will produce an error. Notice that these parameter ranges do *not* define the same parameter space as the one used to construct the emulator (reported in Knabenhans et al. 2018) but a smaller one. The reason for this is that emulation near the boundaries of the construction parameter space might not lead to accurate results.

## Python wrapper _e2py_
## Command line interface (CLI)
An executable called "ee" will be created. To run the executable type 

./ee <&#969;<sub>b</sub>> <&#969;<sub>m</sub>> <n<sub>s</sub>> \<h\> <w<sub>0</sub>> <&#963;<sub>8</sub>> \<z\>

where the seven parameter correspond to the five standard &#923;CDM parameters, the DE equation of state parameter w<sub>0</sub> and redshift z. The first column of the produced output corresponds to the k-mode values at which the boost factor (given in the second column) is measured.

WE URGE EVERYONE TO READ AT LEAST THE SECTION ABOUT PITFALLS (see below).

## User guide

=============================== I M P O R T A N T ===============================<br/>
!!! PLEASE READ THE SECTION ABOUT PITFALLS BELOW IN ORDER TO ENSURE CORRECT RESULTS !!!
============================================================================<br/>

1. Prerequisites:<br/>
   * GNU Scientific Library (GSL)
   * Python2.7 together with numpy, scipy and matplotlib (for post-processing only)
   * CLASS (for post-processing only)
   
2. Building the code:<br/>
   Type "make". An executable called "ee" will be created.

   Make sure not to move the files cosmo.c, cosmo.h and ee.dat.
   They have to be in the same directory as EuclidEmulator.c and
   the executable ee.

3. Usage:<br/>
   ./ee <&#969;<sub>b</sub>> <&#969;<sub>m</sub>> <n<sub>s</sub>> \<h\> <w<sub>0</sub>> <&#963;<sub>8</sub>> \<z\>

   This will print the resulting boost factor to standard output. To store
   it in a file, just use output redirection, i.e. append " > BoostFile.dat"
   to the command above.

4. Computation of the full non-linear power spectrum:<br/>
   1. Produce a linear power spectrum with a Boltzmann code.
   2. Interpolate the linear power spectrum (we suggest a cubic spline interpolation in log space.
   3. Evaluate the interpolated liner power spectrum at the k modes of the emulated boost.
   4. Multiply the boost with the resulting linear power spectrum.

The script `example.sh` includes commands to perform step iv (assuming you have CLASS installed already and your CLASS file explanatory.ini has never been changed). Please change the path to the directory where your CLASS executable is located. Executing `example.sh` will sequentially compute the boost spectrum using EuclidEmulator, compute the corresponding linear power spectrum with CLASS, and finally call `GetPnonlin.py` to compute the non-linear power spectrum.

## Pitfalls

When you want to emulate a full non-linear power spectrum, you really have to make sure that you specify the exact same cosmology for EuclidEmulator to produce the boost factor and for the Boltzmann code you use to predict the linear power spectrum. Often, the parametrization of cosmologies used in the Boltzmann solvers is different than the one used by EuclidEmulator. Make sure the different parametrizations define the exact same cosmology!

Known differences are:

1.  CAMB and CLASS use om_cdm (the cold dark matter density &#969;<sub>cdm</sub>) instead of om_m (the total matter density
    &#969;<sub>m</sub>). Make sure that the following relation is satisfied: 
    <div align="center">&#969<sub>b</sub> + &#969<sub>cdm</sub> = &#969<sub>m</sub> </div>
    If you want to compute the non-linear power spectrum using a EuclidEmulated-boost for a real data set (like e.g. 
    Planck2015), you may find that the reported values doe not obey the above relation. This is most likely due to the fact
    that there is a small contribution due to neutrinos which is taken into account in that data set but not so in this 
    version of our emulator. Here's what you need to do:</br>

    1. To produce the boost factor with EuclidEmulator use &#969;<sub>b</sub> and &#969;<sub>m</sub> as reported in the data set.
    2. To produce the corresponding linear power spectrum use &#969;<sub>b</sub> and set the &#969;<sub>cdm</sub> parameter equal to &#969;<sub>m</sub>-&#969;<sub>b</sub>. Doing so you add the neutrino component to the CDM contribution which is the best that can be done with the current version of EuclidEmulator. Stay tuned as version 2 will allow for neutrinos to be taken into accound.
 
2.  CAMB and CLASS do usually not accept sigma_8 as a parameter for normalization of the power spectrum but rather use A_s. In
    order to convert these two parameters into each other in the context of using EuclidEmulator, you have to use the same
    conversion as is used in the EuclidEmulator code. Convert the parameters using the following proportionality:<br/>
    <div align="center"> A<sub>s</sub>/(2.215 * 10^(-9)) = (&#963;<sub>8</sub>/0.8496)^2
