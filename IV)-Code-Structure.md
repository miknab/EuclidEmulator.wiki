On this page we describe the structure and the components of the EuclidEmulator code in great detail.

## Overview
The full EuclidEmulator code (version 1.1) consists of 3 main parts plus some additional material all of which is structured in separate subdirectories for the sake of cleanliness. The three main parts are:

* `libeuc`, containing the code for a static C library that provides the actual emulator
* `CLI`, containing the C code for a command line interface to use the emulator
* `wrapper`, containing the python wrapper _e2py_ of EuclidEmulator

Additional material is given in

* the `ClassPatch` directory that contains a file `ClassPatch.README.txt` giving information about how to install ClassPatch that is needed in order to compute fully non-linear power spectra with the python wrapper _e2py_.
* the `example` directory containing example scripts for both the CLI and the python wrapper together with plots that show some results produced with EuclidEmulator.

Below we guide the reader through all the components and explain how they work.

## Background information

_This section gives some additional information that may fill some logical gaps in the descriptions below. However, it is not too important at this stage. If you are going through this wiki for the first time, you can safely skip this section and come back later._

For a fully detailed discussion of how the emulator was constructed, please read the publication Knabenhans et al. (2018). Here, we only give the minimum amount of information needed to follow the explanations below.

### EuclidEmulator is based on pre-evaluated cosmological simulations
For the construction of EuclidEmulator version 1.x cosmological dark matter-only simulations were run for a set of 100 cosmologies inside the 6D parameter space discussed in [Usage](<https://github.com/miknab/EuclidEmulator/wiki/III)-Usage#parameter-ranges>) (although the exact parameter ranges used are slightly larger in order to avoid edge effects). How these 100 cosmologies were chosen is also described in the publication. From these simulations we computed the corresponding boost factors. For each simulation, the boost factor was measured at 100 different redshift values between _z_<sub>initial</sub>=200.0 and _z_<sub>final</sub>=0.0 at roughly 2000 different wave numbers (_k_ points). The resulting data hence consisted of roughly 20 million data points in a (6+2)-dimensional space, the six cosmological parameter dimensions plus space (wave number _k_) and time (redshift _z_). Notice that the vector of _k_ values is identical for all boost factors due to how the simulations were set up.

### Data post-processing
1. **Principal component analysis**<br/>
   A principal component analysis was performed in order to expand the boost factor functions in a series in which each summand is a product of a cosmology dependent coefficient ("weight") and a space-time dependent principal component (i.e. a function of _k_ and _z_). 

2. **Polynomial chaos expansion (PCE) of principal component weights**<br/>
   Strictly speaking, EuclidEmulator emulates only the principal component weights. Applying sparse polynomial chaos expansion (SPCE, details can be as well found in Knabenhans et al., 2018 and references therein) EuclidEmulator estimates the values of the principal component weights for cosmologies _in between_ the 100 sampled sets of cosmological parameters for which actual simulations were run. A SPCE is a kind of series expansion in terms of ortho-normal basis functions (in our case these are normalized Legendre polynomials).

To summarize, the emulation itself is the very (double) series expansion described above. To evaluate it, one hence needs the principal component functions, the set of multi-indices specifying which ortho-normal basis functions have to be used and their coefficients. All this data is compiled in the binary data file `ee.dat` (in the `libeuc` subdirectory).

## libeuc: the actual emulator
In the `libeuc` subdirectory, there are two C-code (.c) files, each with a corresponding header (.h) file: 
* `cosmo.c`
* `EuclidEmulator.c`
* `cosmo.h`
* `EuclidEmulator.h.in` (this file is a configurable header, hence the extension ".h.in").

and in addition a binary data file called `ee.dat`. Compiling these codes results in the static library `libeuc.a` which is the core of EuclidEmulator. This library is used by both the CLI and the _e2py_ wrapper.

### `EuclidEmulator.c`
The code in this file consists of a single function (which you will NEVER have to directly interact with)

```C
   void EucEmu(double *CosmoParams, double *Redshifts, int len_z, double **kVals, int *nkVals, double **Boost, int *nBoost)
```

that emulates boost factors, non-linear corrections to matter power spectra. The arguments of this function are:

1. input parameters:
* `*CosmoParams`: a pointer to the input set of cosmological parameters
* `*Redshifts`: a pointer to the input set of redshift values
* `len_z`: the number of input redshift values

2. containers for output parameters:
* `**kVals`: container for the output vector containing the wave numbers
* `*nkVals`: container for the length of the output vector containing the wave numbers
* `**Boost`: container for the output boost factor values
* `*nBoost`: container for the length of the output boost factor values

In this function, first of all, the data file `ee.dat` is mapped into your computer's memory (as the data file is relatively heavy, this speeds up the reading process). Once this is done, the Legendre polynomials are computed up the maximally required polynomial order and evaluated for specified input cosmology. This step requires GSL.

Next, the actual emulation is performed by plugging in all the data into the SPCE in order to compute the principal component weights. We then multiply them with the principal component functions. 

There is an additional interpolation step at the end of this function that allows for any input redshift value (as long as it respects the range). This is necessary as we only have simulation data from a discrete set of 100 different redshifts. To this end, we need information about the time evolution in the given input cosmology which we get from functions in `cosmo.c`.

### `cosmo.c`
This file is part of the [pkdgrav3](www.pkdgrav.com) code (D. Potter & J. Stadel) that was used to produce the cosmological N-body simulations underlying this emulator. It contains (amongst others) the `csmExp2Time` function that is relevant for EuclidEmulator: It converts for a given cosmology the cosmological scale factor _a_ into time.

## CLI: the command line interface
This subdirectory contains the code for the command line interface to the core library `libeuc.a`. This interface consists of two code files:

* `EuclidEmulator.h`: The header file for `EuclidEmulator.c`
* `master.c`: contains the `main` function callable from the command line

When compiled, the resulting executable is named `ee`. If you install the CLI, `ee` is copied to your installation directory.
The `EuclidEmulator.h` file is the same header file as described above in the section about the libeuc library. So we will focus here on the file `master.c`. The main function in this file reads in the command line parameters. It expects seven or more parameters corresponding to six cosmological parameters plus an arbitrary number of redshift values. Hence the call

```bash
   ee 0.0219961 0.1431991 0.96 0.67 -1.0 0.83 0.0
```

would compute the boost factor at redshift _z_=0.0 only while 
```bash
   ee 0.0219961 0.1431991 0.96 0.67 -1.0 0.83 0.0 1.0 2.0 3.0
```
would compute four boost factors at redshifts _z_=0.0, 1.0, 2.0 and 3.0. By default, `ee` prints the results to standard output and in this example looks as follows (we just print to first few lines):

```bash
   # EuclidEmulator Version 1.1 Copyright (C) 2018 Mischa Knabenhans & Joachim Stadel
   # This program comes with ABSOLUTELY NO WARRANTY; for details type `show w'.
   # This is free software, and you are welcome to redistribute it
   # under certain conditions; type `show c' for details.
   #
   # Units:
   # 	 k has units h/Mpc
   # 	 B is dimensionless
   #
   # Cosmology:
   #	dOmega0: 0.31900000
   #	dOmegaRad: 0.00009320
   #	dOmegaDE: 0.68090680
   #
   # Computed 1 of 4 boost factors.
   # Computed 2 of 4 boost factors.
   # Computed 3 of 4 boost factors.
   # Computed 4 of 4 boost factors.
   #
   # ===============================
   # k		B(z=0.000)	B(z=1.000)	B(z=2.000)	B(z=3.000)
   #
   0.006872	0.999476	0.999866	0.999962	0.999992
   0.011990	0.997057	0.998941	0.999538	0.999784
   0.017098	0.994555	0.998038	0.999095	0.999490
   0.022180	0.991291	0.996413	0.998041	0.998703
   0.027419	0.989696	0.995741	0.997654	0.998447
   0.032346	0.987888	0.995588	0.998008	0.998914
   0.037381	0.986229	0.994453	0.997135	0.998256
   0.042447	0.984578	0.994398	0.997508	0.998717
```
 If you want to store the results in a file, please use output redirection to do so, i.e. for instance
```bash
   ee 0.0219961 0.1431991 0.96 0.67 -1.0 0.83 0.0 1.0 2.0 3.0 > boost_z0.0.dat
```
Notice that everything above and including the line `# ===============================` is printed to stderr such that only the resulting data is redirected to the file `boost_z0.0.dat`.

## wrapper: the python wrapper
Next, the components of the python wrapper _e2py_ shall be described in great detail. It shall be emphasized once more that we highly encourage all users to use this wrapper in order to take advantage of many utilities that the CLI does not provide.

### The Cython layer in `EuclidEmulator_BackEnd.pyx`
First it shall be made clear that also the python wrapper _e2py_ uses the C library libeuc in order to compute the boost factors. The interface between python and C is written in the hybrid language Cython and is found in the file `EuclidEmulator_BackEnd.pyx`. The main purpose of this Cython code is to transform back and forth between python an C data structures and types.

The most important function in `EuclidEmulator_BackEnd.pyx` is `emu_boost` with the signature

```python
   def emu_boost(cosmo_par_array, redshift_array)
```
This means, it takes a list or a numpy array with the cosmological parameters as a first and a list or a numpy array with a number of redshift values as a second argument. The function converts these iterables into cython memory views. Moreover, in this function a the data containers for the output data described in the section about [EuclidEmulator.c](https://github.com/miknab/EuclidEmulator/wiki/IV)-Code-Structure#euclidemulatorc) are defined. 

**Remark:** While the chosen implementation with pointers to pointers for output variables might look a bit cumbersome at first sight, we chose this approach because it allows for ignorance of the size of the output data of the function `EucEmu` in `EuclidEmulator.c`. The length of the _k_ vector and the boost vector is hard coded in the binary file `ee.dat` which is only read in inside `EucEmu`. The chosen strategy hence allows to update `ee.dat` without having to rewrite the code.

In a next step. the cython program calls the `EucEmu` function described above. The output data containers with the _k_ vectors and the boost values are converted again into cython memory views and put into a class `Py_EE_class` which takes care of both, conversion to python-understandable data types and proper freeing of memory. 

Compilation of `EuclidEmulator_BackEnd.pyx` results in a shared object file called `EuclidEmulator_BackEnd.so` is moved to the libraries related to your python interpreter. This shared object is the actual callable wrapper that is used at the heart of the python package _e2py_ described below. 

### The e2py python package
With the _e2py_ package we pursue two goals:
* simplifying work flows related to EuclidEmulator
* adding utilities to the core functionality of EuclidEmulator

The python scripts of _e2py_ can be categorized into two groups: the scripts containing functions the users should interact with (let's call them _public_) and scripts that contain functions that shall only be used by other functions and hence are not written for direct access by users (let's call them _private_). 

**Notice:** We follow the common python standard by giving all "private" python scripts a name starting with a underscore (_).  

Most private scripts are "hidden" inside the module `_internal` with the single exception of `_ee_lens.py` which does contain functionalities that shall be used by users in the future but that are not ready yet.

In this subsection, we will go explain the two public python scripts in depth both of which are imported upon execution of

```python
   import e2py
```

As a result, all functions defined in either one of these two python scripts are available as functions of _e2py_, for instance it is possible to compute the boost via `e2py.get_boost` and it is not necessary to call `e2py.ee_observables.get_boost`.

#### `ee_input.py`
This module contains the following set of functions:

* `check_param_range`: checks if a set of cosmological parameters obey the parameter ranges expected by EuclidEmulator.
* `read_parfile`: reads in a parameter file and constructs python dictionaries from its content
* `emu_to_class`: converts EuclidEmulator-formatted parameters into Class-formatted parameters
* `class_to_emu`: converts Class-formatted parameters into EuclidEmulator-formatted parameters

------
| **`check_param_range`** | <i></i> |
| ------------- | ---------------------------------------- |
| Signature | check_param_range(par_dict, csm_index=0) |
| Description | This function checks if all parameters in the dictionary 'par_dict' passed to this function obey the limits set by the emulator.|
| Input | par_dict is a dictionary containing cosmological parameters as expected by EuclidEmulator |
| Input types | type(par_dict)=dict, type(csm_index)=int |
| Output | None |
| Output types | None |
| Effect | If all parameter ranges are obeyed, this function has no effect. Otherwise, a `ValueError` is risen. |

_Example_: 

```python
   In [1]: import e2py
   In [2]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [3]: e2py.check_param_range(MyCosmo)
```

This does not produce any output, as all parameters are inside the bounds. On the other hand

```python
   In [4]: MyCosmo2 = {'om_b': 0.0, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [5]: e2py.check_param_range(MyCosmo2)
```

leads to the output

```python
   Out[5]: ValueError: Parameter range violation in cosmology 0: 
           om_b is set to 0.000000, but should be in the interval      
           [0.0217, 0.0233].
```
----

| **`read_parfile`** | <i></i> |
| ------------- | ---------------------------------------- |
| Signature | read_parfile(filename, sep=',') |
| Description | This function reads in parameter files containing cosmological parameters. By default, this function assumes that the cosmological parameters in the parameter file are comma-separated. This behaviour can be modified by explicitly giving a separator. |
| Input | `filename` is a parameter file, `sep` is the separator between the ''cells'' in the parameter file |
| Input types | type(filename)=str,<br/> type(sep)=str |
| Output | A python dictionary or a list of python dictionaries with the keys being given by the first line in the parameter file and values corresponding to the numbers in the parameter file. |
| Output types | type(output)=dict (if parameter file contains only one line of parameter values),<br/> type(output)=list (if parameter file contains several lines of parameter values) |

_Example_:

Assume there is a parameter file called `TestParFile.csv` with the following content

```bash
   om_b       om_m       n_s    h         w_0   sigma_8
   0.0219961  0.1431991  0.96   0.67    -1.00      0.83
   0.02312    0.1501     0.956  0.72    -0.89      0.81
   0.02173    0.1399     0.968  0.71    -0.95      0.80
```

Notice that the separator is given by a varying number of whitespaces. So, we read in this file as follows

```python
   In [1]: import e2py
   In [2]: e2py.read_parfile(`TestParFile.csv`, sep='\s+')
```
where as a separator we pass a regular expression matching any number of white spaces (at least one). The result is given by:

```python
   Out[2]: [{'h': 0.67000000000000004,
             'n_s': 0.95999999999999996,
             'om_b': 0.021996099999999998,
             'om_m': 0.1431991,
             'sigma_8': 0.82999999999999996,
             'w_0': -1.0},
            {'h': 0.71999999999999997,
             'n_s': 0.95599999999999996,
             'om_b': 0.023119999999999998,
             'om_m': 0.15010000000000001,
             'sigma_8': 0.81000000000000005,
             'w_0': -0.89000000000000001},
            {'h': 0.70999999999999996,
             'n_s': 0.96799999999999997,
             'om_b': 0.021730000000000003,
             'om_m': 0.1399,
             'sigma_8': 0.80000000000000004,
             'w_0': -0.94999999999999996}]  
```
----

| **`emu_to_class`** | <i></i> |
| ------------------ | ------- |
| Signature | emu_to_class(emu_pars_dict) |
| Description | This function converts the set of parameters accepted by EuclidEmulator into a set of parameters accepted by CLASS and CAMB |
| Input | `emu_pars_dict` is a python dictionary with six cosmological parameters. The expected keys are:<br/> `om_b` (lowercase baryon density parameter),<br/> `om_m` (lowercase total matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w_0` (dark energy equation of state parameter),<br/> `sigma_8` (overdensity fluctuation variance). |
| Input type | type(emu_pars_dict)=dict  |
| Output | a python dictionary with cosmological parameters expected by class. The keys are:<br/> `omega_b` (lowercase baryon density parameter),<br/> `omega_cdm` (lowercase cold dark matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w0_fld` (dark energy equation of state parameter),<br/> `A_s` (spectral amplitude). |
| Output type | type(output)=dict  |

_Example_:

Define a cosmology, pass it to `emu_to_class` and obtain a class-formatted dictionary with cosmological parameters:

```python
   In [1]: import e2py
   In [2]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [3]: e2py.emu_to_class(MyCosmo)
```
This is the resulting output:
```python
   Out[3]: {'A_s': 2.1139801637017173e-09,
            'h': 0.67,
            'n_s': 0.96,
            'omega_b': 0.0219961,
            'omega_cdm': 0.12120299999999999,
            'w0_fld': -1.0}
```
----

| **`class_to_emu`** | <i></i> |
| ------------------ |-------  |
| Signature | class_to_emu(class_pars_dict) |
| Description | This function converts the set of parameters accepted by CLASS and CAMB into a set of parameters accepted by EuclidEmulator |
| Input | `class_pars_dict` is a python dictionary with six cosmological parameters. The expected keys are:<br/> `omega_b` (lowercase baryon density parameter),<br/> `omega_cdm` (lowercase cold dark matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w0_fld` (dark energy equation of state parameter),<br/> `A_s` (spectral amplitude).|
| Input type | type(class_pars_dict)=dict |
| Output | a python dictionary with key corresponding to cosmological parameters expected by class. The keys are:<br/> `om_b` (lowercase baryon density parameter),<br/> `om_m` (lowercase total matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w_0` (dark energy equation of state parameter),<br/> `sigma_8` (overdensity fluctuation variance). |
| Output type | type(output)=dict |

_Example_:

Define a cosmology in CLASS-format, pass it to the function `class_to_emu` and obtain a EuclidEmulator-formatted python dictionary with cosmological parameters:

```python
   In [1]: import e2py
   In [2]: MyCosmoClass={'A_s': 2.1e-09, 'h': 0.72, 'n_s': 0.96, 'omega_b': 0.02222, 'omega_cdm': 0.1212, 'w0_fld': -1.0}
   In [3]: e2py.class_to_emu(MyCosmoClass) 
```
The output the looks like:
```python
   Out[3]: {'h': 0.72,
            'n_s': 0.96,
            'om_b': 0.02222,
            'om_m': 0.14342,
            'sigma_8': 0.827250971441976,
            'w_0': -1.0}
```
#### `ee_observables.py`
This module contains the following set of functions:

* `get_boost`: calls the emulator core (via the cython layer) to compute the boost factor
* `get_plin`: calls Class to compute the linear power spectrum
* `get_pnonlin`: combines linear power spectra and boost factor into a non-linear power spectrum
* `sgaldist`: computes a source galaxy distribution (used for weak lensing studies)

----
| **`get_boost`** | <i></i> |
| ------------------ |-------  |
| Signature | get_boost(emu_pars_dict, redshifts) |
| Description | This function computes (emulates) the boost factors for the given cosmology at all passed redshift values. This function runs independently of CLASS. |
| Input | `emu_pars_dict` contains the cosmology and `redshifts` the redshifts at which the boost shall be computed. They keys expected in `emu_pars_dict` are:<br/> `om_b` (lowercase baryon density parameter),<br/> `om_m` (lowercase total matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w_0` (dark energy equation of state parameter),<br/> `sigma_8` (overdensity fluctuation variance)|
| Input type | type(emu_pars_dict)=dict<br/> type(redshifts)=int, float, list or numpy.ndarray |
| Output | a python dictionary with keys 'B' and 'k' corresponding to the boost factor values and the _k_ values at which the boost is computed. |
| Output type | type(output)=dict |

_Example 1_:

Let's first have a look how the boost factor for a given cosmology is computed at one single redshift:
```python
   In [1]: import e2py
   In [2]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [3]: e2py.get_boost(MyCosmo,0.5)
```
The output is:
```python
   Out[3]: # Computed 1 of 1 boost factors.
           {'B': array([ 0.9997385 ,  0.99826641,  0.99680089, ..., 22.8561094 ,
                   22.85609302, 22.85952702]),
            'k': array([0.00687215, 0.01199   , 0.0170982 , ..., 5.51663   , 5.52166   ,
                    5.52669   ])}
```

_Example 2_:

Now we'll show how the boost factor for a given cosmology is computed at several different redshifts with only one call of `get_boost`:
```python
   In [1]: import e2py
   In [2]: import numpy as np

   In [3]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [4]: zvec = np.linspace(0.0,5.0,5)

   In [5]: e2py.get_boost(MyCosmo,zvec)
```
The output is:
```python
   Out[5]: # Computed 1 of 5 boost factors.
           # Computed 2 of 5 boost factors.
           # Computed 3 of 5 boost factors.
           # Computed 4 of 5 boost factors.
           # Computed 5 of 5 boost factors.
           {'B': {'z0': array([ 0.99947578,  0.99705664,  0.99455529, ..., 29.980257  ,
                    29.98188102, 29.98566645]),
             'z1': array([ 0.9999065 ,  0.99915842,  0.99842694, ..., 18.17388075,
                    18.17112057, 18.17527751]),
             'z2': array([ 0.99998278,  0.99968334,  0.99933467, ..., 10.50938516,
                    10.5208513 , 10.52581194]),
             'z3': array([0.9999999 , 0.99988819, 0.99963588, ..., 5.27193775, 5.2788227 ,
                     5.28529626]),
             'z4': array([0.99999642, 0.99999246, 0.99975585, ..., 2.88413457, 2.88578951,
                     2.8879599 ])},
            'k': array([0.00687215, 0.01199   , 0.0170982 , ..., 5.51663   , 5.52166   ,
                     5.52669   ])}
```
The result is now a nested python dictionary. While the value for the key 'k' is always a single np.ndarray, the value for the key 'B' is now a dictionary itself with keys `z0`,`z1`,`z2`, etc. where `z0` refers to the first, 'z1' to the second redshift etc. in the array `zvec`.

----
| **`get_plin`** | <i></i> |
| ------------------ |-------  |
| Signature | get_plin(emu_pars_dict, kvec, redshifts) |
| Description | This function passes the input parameters on to classee (or if not available to classy) and tells it to compute the linear power spectrum for the given cosmology, at the given _k_ modes and redshifts.<br/> ***IMPORTANT:*** This function relies on an installation of classee (or at least classy). If none of these CLASS python wrappers is installed, this function does not work. If you only have the official classy installed, there are many cases were this function will fail (e.g. if `kvec` contains more than 31 elements). Classee is the wrapper of a patched version of CLASS that allows for instance also for longer `kvec`.|
| Input | `emu_pars_dict` contains the cosmology and `redshifts` the redshifts at which the boost shall be computed. They keys expected in `emu_pars_dict` are:<br/> `om_b` (lowercase baryon density parameter),<br/> `om_m` (lowercase total matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w_0` (dark energy equation of state parameter),<br/> `sigma_8` (overdensity fluctuation variance)<br/><br/> `kvec` contains the _k_ values and `redshifts` the redshifts at which the linear power spectrum shall be computed. |
| Input type | type(emu_pars_dict)=dict<br/> type(kvec)=int, float, list or numpy.ndarray<br/> type(redshifts)=int, float, list or numpy.ndarray |
| Output | a python dictionary with keys `k` and `P_lin` corresponding to the _k_ values at which the linear power spectrum (stored in `P_lin`) is computed. |
| Output type | type(output)=dict |

_Example 1_:

Let's first have a look how the linear power spectrum for a given cosmology is computed at one single redshift:
```python
   In [1]: import e2py
   In [2]: import numpy as np

   In [3]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [4]: kvec = np.logspace(-2,1,2000)
   In [5]: e2py.get_plin(MyCosmo,kvec,0.5)
```
The output looks like:
```python
   Out[5]: {'P_lin': array([1.30502632e+04, 1.30684970e+04, 1.30866665e+04, ...,
                   1.39711652e-01, 1.38453422e-01, 1.37206384e-01]),
            'k': array([ 0.01      ,  0.01003462,  0.01006935, ...,  9.93112617,
                   9.96550358, 10.        ])}
```

_Example 2_:

Again, we'll show how the output changes if multiple redshift values are passed to the function `get_plin`:
```python
   In [1]: import e2py
   In [2]: import numpy as np

   In [3]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [4]: kvec = np.logspace(-2,1,2000)
   In [5]: zvec = np.linspace(0.0,5.0,5)

   In [6]: e2py.get_plin(MyCosmo,zvec)
```
The output is:
```python
   Out[6]: {'P_lin': {'z0': array([2.21346334e+04, 2.21655713e+04, 2.21963998e+04, ...,
                     2.36966378e-01, 2.34832272e-01, 2.32717149e-01]),
            'z1': array([6.57324292e+03, 6.58242638e+03, 6.59157715e+03, ...,
                     7.03717800e-02, 6.97380242e-02, 6.91099052e-02]),
            'z2': array([2.84560139e+03, 2.84957535e+03, 2.85353506e+03, ...,
                     3.04657578e-02, 3.01913970e-02, 2.99194763e-02]),
            'z3': array([1.56214899e+03, 1.56433189e+03, 1.56650696e+03, ...,
                     1.67256033e-02, 1.65749837e-02, 1.64257038e-02]),
            'z4': array([9.83045149e+02, 9.84418708e+02, 9.85787346e+02, ...,
                     1.05259034e-02, 1.04311160e-02, 1.03371715e-02])},
            'k': array([ 0.01      ,  0.01003462,  0.01006935, ...,  9.93112617,
                     9.96550358, 10.        ])}
```
The result is now again a nested python dictionary. While the value for the key `k` is always a single np.ndarray, the value for the key `P_lin` is now a dictionary itself with keys `z0`,`z1`,`z2`, etc. where `z0` refers to the first, `z1` to the second redshift etc. in the array `zvec`.

----
| **`get_pnonlin`** | <i></i> |
| ------------------ |-------  |
| Signature | get_pnonlin(emu_pars_dict, redshifts) |
| Description | This function passes the input parameters on to `get_boost` from where a boost factor and the corresponding vector of _k_ values is obtained. The cosmological parameters, the redshifts and now also the _k_ vector are passed to `get_plin` where a linear power spectrum is computed. The resulting linear power spectrum is multiplied with the boost factor resulting in a fully non-linear power spectrum <br/> ***IMPORTANT:*** This function relies on an installation of classee (or at least classy) because it calls `get_plin`. If none of these CLASS python wrappers is installed, this function does not work. If you only have the official classy installed, there are many cases were this function will fail (e.g. if `kvec` contains more than 31 elements). Classee is the wrapper of a patched version of CLASS that allows for instance also for longer `kvec`.|
| Input | `emu_pars_dict` contains the cosmology and `redshifts` the redshifts at which the boost shall be computed. They keys expected in `emu_pars_dict` are:<br/> `om_b` (lowercase baryon density parameter),<br/> `om_m` (lowercase total matter density parameter),<br/> `n_s` (spectral index),<br/> `h` (dimensionless Hubble parameter),<br/> `w_0` (dark energy equation of state parameter),<br/> `sigma_8` (overdensity fluctuation variance)<br/><br/> `redshifts` contains the redshifts at which the linear power spectrum shall be computed. |
| Input type | type(emu_pars_dict)=dict<br/> type(redshifts)=int, float, list or numpy.ndarray |
| Output | a python dictionary with keys `k`, `B`, `P_lin` and `P_nonlin` is returned. |
| Output type | type(output)=dict |

_Example 1_:

Let's first have a look once more how the linear power spectrum for a given cosmology is computed at one single redshift:
```python
   In [1]: import e2py

   In [2]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [3]: e2py.get_pnonlin(MyCosmo,kvec,0.5)
```
The output looks like:
```python
   Out[3]: {'B': array([ 0.9997385 ,  0.99826641,  0.99680089, ..., 22.8561094 ,
                   22.85609302, 22.85952702]),
            'P_lin': array([1.08142879e+04, 1.39034360e+04, 1.46366161e+04, ...,
                    6.40780294e-01, 6.39284317e-01, 6.37793169e-01]),
            'P_nonlin': array([1.08114600e+04, 1.38793332e+04, 1.45897920e+04, ...,
                    1.46457445e+01, 1.46115418e+01, 1.45796502e+01]),
            'k': array([0.00687215, 0.01199   , 0.0170982 , ..., 5.51663   , 5.52166   ,
                    5.52669   ])}
```

_Example 2_:

Again, we'll show how the output changes if multiple redshift values are passed to the function `get_plin`:
```python
   In [1]: import e2py
   In [2]: import numpy as np

   In [3]: MyCosmo = {'om_b': 0.0219961, 'om_m': 0.1431991, 'n_s': 0.96, 'h': 0.67, 'w_0': -1.0, 'sigma_8': 0.83}
   In [4]: zvec = np.linspace(0.0,5.0,5)

   In [5]: e2py.get_pnonlin(MyCosmo,zvec)
```
The output is:
```python
   Out[5]: {'B': {'z0': array([ 0.99947578,  0.99705664,  0.99455529, ..., 29.980257  ,
                    29.98188102, 29.98566645]),
             'z1': array([ 0.9999065 ,  0.99915842,  0.99842694, ..., 18.17388075,
                    18.17112057, 18.17527751]),
             'z2': array([ 0.99998278,  0.99968334,  0.99933467, ..., 10.50938516,
                    10.5208513 , 10.52581194]),
             'z3': array([0.9999999 , 0.99988819, 0.99963588, ..., 5.27193775, 5.2788227 ,
                     5.28529626]),
             'z4': array([0.99999642, 0.99999246, 0.99975585, ..., 2.88413457, 2.88578951,
                     2.8879599 ])},
            'P_lin': {'z0': array([1.83423598e+04, 2.35822883e+04, 2.48255618e+04, ...,
                     1.08690082e+00, 1.08436409e+00, 1.08183552e+00]),
             'z1': array([5.44710892e+03, 7.00291590e+03, 7.37211709e+03, ...,
                     3.22771277e-01, 3.22017861e-01, 3.21266874e-01]),
             'z2': array([2.35798326e+03, 3.03156862e+03, 3.19139872e+03, ...,
                     1.39740090e-01, 1.39414032e-01, 1.39089020e-01]),
             'z3': array([1.29443630e+03, 1.66424948e+03, 1.75200280e+03, ...,
                     7.67190550e-02, 7.65401000e-02, 7.63617184e-02]),
             'z4': array([8.14578373e+02, 1.04731950e+03, 1.10255481e+03, ...,
                     4.82807564e-02, 4.81681378e-02, 4.80558800e-02])},
            'P_nonlin': {'z0': array([18332.74443775, 23512.87712884, 24690.39381023, ...,
                    32.58556583,    32.51127505,    32.43955915]),
             'z1': array([5.44659961e+03, 6.99702237e+03, 7.36052028e+03, ...,
                     5.86600669e+00, 5.85142539e+00, 5.83911459e+00]),
             'z2': array([2.35794265e+03, 3.03060864e+03, 3.18927539e+03, ...,
                     1.46858243e+00, 1.46675429e+00, 1.46402487e+00]), 
             'z3': array([1.29443617e+03, 1.66406340e+03, 1.75136487e+03, ...,
                     4.04458082e-01, 4.04041617e-01, 4.03594304e-01]),
             'z4': array([8.14575458e+02, 1.04731161e+03, 1.10228563e+03, ...,
                     1.39248198e-01, 1.39003107e-01, 1.38783454e-01])},
             'k': array([0.00687215, 0.01199   , 0.0170982 , ..., 5.51663   , 5.52166   ,
                     5.52669   ])}
```
The result is now again a nested python dictionary. While the value for the key `k` is always a single np.ndarray, the value for the keys `B`, `P_lin` and `P_nonlin` are now a dictionary themselves with keys `z0`,`z1`,`z2`, etc. where `z0` refers to the first, `z1` to the second redshift etc. in the array `zvec`.

---

| **`sgaldist`** | <i></i> |
| ------------- | ---------------------------------------- |
| Signature | sgaldist(alpha=2.0, beta=1.5, z_mean=0.9) |
| Description | This function takes three (optional) keyword arguments (or any subset thereof) and returns a source galaxy distribution according to the standard distribution function given by<br/><br/> _n_(_z_; alpha, beta, z_mean) = (_z_/_z_<sub>0</sub>)<sup>alpha</sup> exp[-(_z_/_z_<sub>0</sub>)<sup>beta</sup>]<br/><br/>where _z_<sub>0</sub> = z_mean/1.412. Notice that the default values of alpha, beta and z_mean are as listed in 'Signature'.|
| Input | the input parameters are the parameters of the distribution function _n_(_z_) mentioned above.|
| Input types | type(alpha)=float,<br/>type(beta)=float,<br/>type(z_mean)=float|
| Output | This function returns an object that is similar to a function object in the sense that it takes arguments. To be precise, the returned object takes a numpy.ndarray of redshifts as arguments and computes the corresponding source galaxy distribution in redshift based on the passed parameters.  |
| Output types | type(output)=e2py._internal._ee_aux.Function (EuclidEmulator internal type) |

_Example_:

This example shows how one obtains a full source galaxy distribution data set for three non-default parameters:

```python
   In [1]: import e2py
   In [2]: import numpy as np
 
   In [3]: n_func = e2py.sgaldist(alpha=2.1, beta=1.45, z_mean=0.95)
```
Printing `n_func` just tells us that it is an object of a specific type stored at a certain address:
```python
   In [4]: n_func
   Out[4]: <e2py._internal._ee_aux.Function at 0x7f18a3f3fb10>
```
In order to get actual numbers (that we could plot, for instance), we have to evaluate that returned function at a set of redshift values:
```python
   In [5]: zvec = np.linspace(0.0,5.0,2000)
   In [6]: nvec = n_func(zvec)
```
The return value `nvec` is now a numpy.array:
```python
   In [7]: nvec
   Out[7]: array([0.00000000e+00, 1.59586335e-05, 6.83806371e-05, ...,
                  1.53668354e-06, 1.51799344e-06, 1.49952539e-06])
```

## ClassPatch 
Inside this subdirectory you find a file `ClassPatch.README.txt` that gives some hints on how to install _classee_, the python wrapper of that version of the CLASS code that is patches such that it can be used by EuclidEmulator. This directory may be used as a download directory for the ClassPatch code (see: https://github.com/miknab/ClassPatch). The thought behind this is that this patch is tailored to be used by EuclidEmulator so it makes sense to keep these two codes at the same place. But of course, this is not mandatory at all and you can download, build and install ClassPatch wherever you want on your system. As long as you follow the installation instruction of the ClassPatch code, it should always work (please report if it does not).

## examples
In addition, the following files are in the EuclidEmulator repository:

`EuclidRef_Class.ini`<br/>
`GetPnonlin.py`<br/>
`example.sh`<br/>

`EuclidRef_Class.ini` is a CLASS parameter file specifying the relevant parameters for the Euclid reference cosmology. REMARK: &#937;<sub>rad</sub> is uniquely determined by the CMB temperature T<sub>CMB</sub>. Since &#937;<sub>rad</sub> was fixed for all cosmologies in the experimental design (cf. reference paper by Knabenhans et al., 2018; submitted), it must not be changed. Notice further, that the parameter A_s has to be chosen in accordance to the Emulator input parameter &#963;<sub>8</sub>. 

The python script `GetPnonlin.py` reads in both, the linear power spectrum (produced by CAMB) and the boost factor, from the respective data files. It then interpolates the linear power spectrum (using cubic splines in log space) in order to evaluate the interpolated function at the k-points given in the boost factor file. The non-linear power spectrum is then computed therefrom and plotted. The result is shown in `ExamplePlot.pdf`. This plot shows one of the curves displayed in Knabenhans et al. (2018), Fig. 9.

The bash script `example.sh` executes the two scripts described above: first, EuclidEmulator evaluates a boost factor for the Euclid reference cosmology at z=0.5. Second, CLASS is called to produce the corresponding linear power spectrum (together with a non-linear fit according to Takahashi's halo model, cf. Takahashi et al. 2012). Next, `GetPnonlin.py` is executed to combine the results.