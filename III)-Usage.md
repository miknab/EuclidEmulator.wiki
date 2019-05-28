This user manual should provide a more in-depth explanation of how to use EuclidEmulator. If you are more interested in a quick start, please refer to the [README](https://github.com/miknab/EuclidEmulator#quick-start).

## General
EuclidEmulator is meant to be easy to use and to provide certain flexibility. Hence both, a python package and a command line interface are provided as the first one is very convenient to use while the CLI might be easier to include into bigger pipelines. Another reason to use the CLI could be that you prefer to work with CAMB instead of CLASS (the _e2py_ package sofar only supports CLASS).

Below it is described in detail how to work with each of these tools.

The underlying model used to construct this emulator is the six parameter model consisting of the dark energy equation of state parameter _w_<sub>0</sub> and the five standard &Lambda;CDM parameters being the baryonic energy density _&Omega;_<sub>b</sub>_h_<sup>2</sup>=_&omega;_<sub>b</sub>, the total matter energy density _&Omega;_<sub>m</sub>_h_<sup>2</sup>=_&omega;_<sub>m</sub>, the spectral index _n_<sub>s</sub>, the (dimensionless) Hubble parameter _h_ and the variance of the density fluctuation field _&sigma;_<sub>8</sub> which for the power spectrum is a normalization constant.

### Parameter ranges
Irrespective of whether you use EuclidEmulator via the python package _e2py_ or the CLI, there is a fixed range for each cosmological parameter that has to be obeyed. For the emulation of the boost, the cosmological parameters have to be within the following ranges:

0.0217 <= _&omega;_<sub>b</sub>    <= 0.0233<br/>
0.1326 <= _&omega;_<sub>m</sub>    <= 0.1526<br/>
0.9345 <= _n_<sub>s</sub>     <= 0.9965<br/>
0.6251 <= _h_       <= 0.7211<br/>
-1.250 <= _w_<sub>0</sub>     <= -0.750<br/>
0.7684 <= _&sigma;_<sub>8</sub> <= 0.8614<br/>

The redshift has to be 0.0 <= _z_ <= 5.0.

Input values outside this range will produce an error. Notice that these parameter ranges do *not* define the same parameter space as the one used to construct the emulator (reported in Knabenhans et al. 2018) but a smaller one. The reason for this is that emulation near the boundaries of the construction parameter space might not lead to accurate results.

### Units
The units of both `Plin`and `Pnonlin` are given in (Mpc/_h_)<sup>3</sup>, the boost factor `B` is dimensionless and the wave numbers _k_ are given in units of _h_/Mpc.

## Python wrapper _e2py_
For the description of how to use the python package _e2py_ we assume that you followed the [installation instruction for EuclidEmulator](<https://github.com/miknab/EuclidEmulator/wiki/II)-From-download-to-installation>). You can now use _e2py_ and its functionality in a python interpreter or a jupyter notebook.

#### Getting started
Start by importing the _e2py_ package as usual:
```bash
   import e2py
```
Notice that this should work irrespective of your current working directory. In ipython, a jupyter notebook or most python IDEs you can now e.g. type `e2py.` and hit tab. The submodules and available functions will be listed. You can get more detailed information about each item in the usual way of typing its name in the python prompt and append a question mark (?). For example

```python
   e2py.get_boost?
```

will lead to the following output:

```
   Signature:   get_boost(emu_pars_dict, redshifts [, kvec=None, verbosity=True])

   Description: Computes the non-linear boost factor for a cosmology
                defined in emu_pars_dict (a python dictionary containing
                the values for the 6 LCDM parameters) at specified
                redshift stored in a list or numpy.ndarray.
                Optionally, a list or numpy.ndarray of k modes can be passed to the
                function via the keyword argument "kvec". Then, by setting
                verbose=False, it is possible to fully suppress any verbose
                information about how the code progresses.

   Input types: python dictionary (with the six cosmological parameters)
                list or numpy.ndarray (with redshift values)

                :OPTIONAL:
                list or numpy.ndarray (with k mode values)
                boolean (verbosity)

   Output type: python dictionary

   Related:     get_plin, get_pnonlin
   File:        ~/anaconda2/lib/python2.7/site-packages/e2py/ee_observables.py
   Type:        function
```

All modules and functions will be explained in more detail in the chapter [code structure](<https://github.com/miknab/EuclidEmulator/wiki/IV)-Code-Structure>) of this wiki.

#### Definition of a cosmology
All functions in _e2py_ expect cosmologies to be defined in python dictionaries like so
```python
   MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
```
The keys have to be exactly the ones mentioned in this example. You can either define a cosmology this way manually or you can use the function `read_parfile` in order to read in a parameter file (this allows to read in several cosmologies at once). As an example, the file `example/TestParFile.csv` contains three cosmologies and looks as follows
```bash
   om_b       om_m       n_s    h         w_0   sigma_8
   0.0219961  0.1431991  0.96   0.67    -1.00      0.83
   0.02312    0.1501     0.956  0.72    -0.89      0.81
   0.02173    0.1399     0.968  0.71    -0.95      0.80
```
The labels in the first line of this file will be used as labels in the resulting dictionaries. So, in principle any labels can be used and they can be used in any order. If you use a different set of variables, though, you are responsible yourself to convert the parameters such that they match the EuclidEmulator parameters introduced above. Further, while by default the separator between labels and values is assumed to be ",", other seperators are allowed as well as is shown in this very example where a varying number of whitespaces is used as a separator. This `TestParFile.csv` can be read in as follows:

```python
   e2py.read_parfile('/path/to/TestParFile.csv', sep='\s+')
```
where we used a regular expression (regex) to specify the separator. As a result one obtains a list of three python dictionaries each containing one of the cosmologies specified in the parameter file (in order).

#### Core functionality: Computing boost factors and power spectra
The main functionality of EuclidEmulator version 1.1 is the computation of dark matter power spectra _P_(_k_). The full non-linear _P_<sub>nonlin</sub>(_k_) is a product of the linear contribution _P_<sub>lin</sub>(_k_) and the so called boost factor _B_(_k_):

<div align="center"> <i>P</i><sub>nonlin</sub>(<i>k</i>) = <i>P</i><sub>lin</sub>(<i>k</i>)<i>B</i>(<i>k</i>) </div>

Each of these three functions can be accessed in EuclidEmulator. Assuming a cosmology is defined in a python dictionary called _MyCosmo_, the non-linear power spectrum can be computed via

```python
   z = 0.5 #setting the redshift to 0.5
   Pnl = e2py.get_pnonlin(MyCosmo, z)
```

`Pnl` is again a dictionary of the format `{'Pnonlin': ..., 'Plin': ..., 'B': ..., 'k': ...}` . Notice that the function `get_pnonlin` also allows for the redshift variable `z` to be of type list or numpy.ndarrays. In this case the resulting `Pnl` is a nested dictionary where each of the fields `Pnonlin`, `Plin` and `B` is a dictionary itself with the labels `z1`, `z2`, `z3`,... referring to the individual redshifts specified in the redshift variable.

*NOTICE:* The number of redshifts at which you ask EuclidEmulator to produce non-linear power spectra is limited. Usually this upper limit is 100 (sometimes already a bit less). This is a problem of CLASS (there is no such limit for boost factors whose computation does not rely on CLASS).

The `get_boost` function is called in exactly the same way

```python
   z = 0.5 #setting the redshift to 0.5
   Pnl = e2py.get_boost(MyCosmo, z)
```

while for calling `get_plin` one has to provide in addition a vector of _k_ values at which CLASS (classy) evaluates the linear power spectrum.

You _can_ also pass a vector of _k_ modes to `e2py.get_boost` and `e2py.get_pnonlin` via the keyword argument `kvec`. For example, the following code is valid:

```python
   import e2py
   import numpy as np

   # Define cosmology
   MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}

   # Define a number of redshifts
   zlist = [0.0, 0.1, 0.5, 1.0]

   # Define a vector of k modes
   k = np.logspace(-2,1,1000)

   # Compute the nonlinear power spectrum
   result = e2py.get_pnonlin(MyCosmo, zlist, kvec=k)
```

**What happens behind the scenes when calling `get_pnonlin`:** When you compute the non-linear power spectrum with EuclidEmulator, first the `get_boost` is run which calls the actual wrapper of the core of EuclidEmulator, a static C library called `libeuc.a. A dictionary containing a set of _k_ values and the corresponding boost values is returned. _THE VECTOR WITH_ k _VALUES RETURNED BY `get_boost` IS ALWAYS THE SAME_. With the same cosmology and the additional information at what _k_ values the boost factor was computed, `get_plin`is called for the same redshift values as `get_pnonlin`. The linear power spectrum is computed with classy, the python wrapper of the CLASS code. The resulting linear power spectrum and the boost factor are multiplied to get the non-linear power spectra. Notice that all interpolation is done inside classy.

*NOTICE:* Even without classy you can still use EuclidEmulator to emulate boost factors. You won't be able to compute full power spectra, though.

#### Further functionality
There is further functionality "hidden" in the EuclidEmulator code. Apart from the function `get_pconv` in the `ee_observables` module (which is still disabled), this further functionality is in the module `_ee_lens` or or in `_internal`. Notice that we follow the common pythonic naming scheme by prepending these module names with a "_" to make clear that they should be considered "private". The reason for this is that these modules contain functions that are not yet tested enough.

***If you manually import and use any module whose name starts with a "_", we do not take any responsibility for the outcome.***

Many functions will become "public" in the future as soon as they have undergone enough testing.

#### Auxiliary functions
There is a hand full of auxiliary functions available in _e2py_. What they do in detail and how they have to be called is described in their docstrings and in the [code structure](<https://github.com/miknab/EuclidEmulator/wiki/IV)-Code-Structure>) part of this wiki.

## Command line interface (CLI)
#### General usage of the CLI
An executable called "ee" will be created. To run the executable type 

ee <_&omega;_<sub>b</sub>> <_&omega;_<sub>m</sub>> <_n_<sub>s</sub>> \<_h_\> <_w_<sub>0</sub>> <_&sigma;_<sub>8</sub>> \<_z_<sub>1</sub>\> [\<_z_<sub>2</sub>\> \<_z_<sub>3</sub>\> ...]

Here we assume that the executable `ee` is located in a directory in your `$PATH`. Notice that you can pass more than one redshift: The executable `ee` accepts an arbitrary number of arguments (at least seven = six comsological parameters + one redshift) where all input parameters at position 7 and higher are considered as redshifts. The first column of the produced output corresponds to the k-mode values at which the boost factor(s) (given in the second and potentially following columns) is measured. To store this reult in a file, just use output redirection, i.e. append " > BoostFile.dat" to the command above.

#### Example
Here we give an example for the usage of the CLI using the Euclid reference cosmology at redshifts _z_<sub>1</sub>=0.5 and _z_<sub>2</sub>=1.2:

```bash
   ee 0.0219961 0.1431991 0.96 0.67 -1.0 0.83 0.5 1.2 > myResult.dat
```
The result is stored in a file called `myResult.dat`.

#### Post processing
WE URGE EVERYONE TO READ AT LEAST THE SECTION ABOUT PITFALLS (see below).

You may want to compute full non-linear power spectra from the boost factors you calculated with EuclidEmulator. In this case proceed as follows:

   1. Produce a linear power spectrum with a Boltzmann code.
   2. Interpolate the linear power spectrum (we suggest a cubic spline interpolation in log space.
   3. Evaluate the interpolated liner power spectrum at the k modes of the emulated boost.
   4. Multiply the boost with the resulting linear power spectrum.

The script `example.sh` in the `example` directory includes commands to perform these four steps (assuming you have CLASS installed already and your CLASS file explanatory.ini has never been changed). Please change the path to the directory where your CLASS executable is located. Executing `example.sh` will sequentially compute the boost spectrum using EuclidEmulator, compute the corresponding linear power spectrum with CLASS, and finally call `GetPnonlin.py` to compute the non-linear power spectrum.

#### Pitfalls of the EuclidEmulator CLI

When you want to emulate a full non-linear power spectrum, you really have to make sure that you specify the exact same cosmology for EuclidEmulator to produce the boost factor and for the Boltzmann code you use to predict the linear power spectrum. Often, the parametrization of cosmologies used in the Boltzmann solvers is different than the one used by EuclidEmulator. Make sure the different parametrizations define the exact same cosmology!

Known differences are:

1.  CAMB and CLASS use om_cdm (the cold dark matter density &#969;<sub>cdm</sub>) instead of om_m (the total matter density
    _&omega;_<sub>m</sub>). Make sure that the following relation is satisfied: 

    <div align="center"><i>&omega;</i><sub>b</sub> + <i>&omega;</i><sub>cdm</sub> = <i>&omega;</i><sub>m</sub> </div>

    If you want to compute the non-linear power spectrum using a EuclidEmulated-boost for a real data set (like e.g. 
    Planck2015), you may find that the reported values doe not obey the above relation. This is most likely due to the fact
    that there is a small contribution due to neutrinos which is taken into account in that data set but not so in this 
    version of our emulator. Here's what you need to do:</br>

    1. To produce the boost factor with EuclidEmulator use _&omega;_<sub>b</sub> and _&omega;_<sub>m</sub> as reported in the data set.
    2. To produce the corresponding linear power spectrum use _&omega;_<sub>b</sub> and set the _&omega;_<sub>cdm</sub> parameter equal to _&omega;_<sub>m</sub>-_&omega;_<sub>b</sub>. Doing so you add the neutrino component to the CDM contribution which is the best that can be done with the current version of EuclidEmulator. Stay tuned as version 2 will allow for neutrinos to be taken into account.
 
2.  CLASS versions 2.6.3 and higher do accept sigma8 as a parameter. EuclidEmulator can hence pass on sigma_8 to classy and there is no need to convert sigma_8 to A_s. However, CAMB only accepts A_s. Thus, when comparing results from EuclidEmulator to results produced by CAMB one must make sure that the values for sigma_8 and A_s match. 