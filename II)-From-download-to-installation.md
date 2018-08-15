## Prerequesites
The EuclidEmulator is so far written to work on Linux and MacOS. It has been tested with the following operating systems 

* LINUX openSUSE LEAP 15.0 

The code depends on a couple of third party libraries. You need to have installed:

* GSL (GNU Scientific Library, https://www.gnu.org/software/gsl/), version 1.3 or higher
* CMake (https://cmake.org), version 3.5 or higher

If you intend to build the python2 package, you further need the following set of third party libraries:

* Cython (https://github.com/cython/cython), version 0.27.3 or higher
* Numpy (tested version: 1.14.2)
* Scipy (tested version: 1.0.1)
* Pandas (tested version: 0.20.3)
* Contextlib (tested version: 0.5.5)

In order to fully exploit the power of EuclidEmulator you need in addition our patched version of CLASS (credits to: Jeppe Mosgaard Dakin) you can download or clone from [here](https://github.com/miknab/ClassPatch). Without the python wrapper of this CLASS patch (we call it "classee"), EuclidEmulator cannot execute the `get_plin` function (for more details see which computes linear matter power spectra (notice that many functions in EuclidEmulator depend on `get_plin`).


**NOTICE:** Both older and newer versions of the listed third party library might also work. If you find a required library that is missing in this list or if you successfully test this piece of software with some older version of a required library, please let me know such that I can update the documentation.

## Environment
If you want to install EuclidEmulator on a machine, you must have write permission. In case you have root access to the machine you want to use this software on, everything should work out-of-the-box. In case it does not, please inform me about it with detailed descriptions of your machine, hardware, operating system etc.
## Download
## Configuration
