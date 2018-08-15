## Prerequesites
The EuclidEmulator is so far written to work on Linux and MacOS. It has been tested with the following operating systems 

* Scientific Linux release 6.9
* Linux openSUSE LEAP 15.0 
* MacOS X High Sierra

## Dependencies
The code depends on a couple of third party libraries. Some of them are needed in all cases (termed "REQUIRED"), some are optional in the sense that you can still use EuclidEmulator if they are not installed on your machine, but the functionality is severely reduced (basically to the core functionality of emulating the dark matter boost factor). We ***highly recommend*** to install all dependencies as only then the full power of EuclidEmulator can be exploited.

#### REQUIRED LIBRARIES
You need to have installed:

* GSL (GNU Scientific Library, https://www.gnu.org/software/gsl/), version 1.3 or higher
* CMake (https://cmake.org), version 3.5 or higher

#### RECOMMENDED (BUT OPTIONAL) LIBRARIES
If you intend to build the python2 package, you further need the following set of third party libraries:

* Cython (https://github.com/cython/cython), version 0.27.3 or higher
* Numpy (tested version: 1.14.2)
* Scipy (tested version: 1.0.1)
* Pandas (tested version: 0.20.3)
* Contextlib (tested version: 0.5.5)
* ClassPatch (credits to: Jeppe Mosgaard Dakin; https://github.com/miknab/ClassPatch)

**NOTICE:** Both older and newer versions of the listed third party library might also work. If you find a required library that is missing in this list or if you successfully test this piece of software with some older version of a required library, please let me know such that I can update the documentation.

**REMARK ABOUT ClassPatch**: Without the python wrapper of this CLASS patch (we call it "classee"), EuclidEmulator cannot execute the `get_plin` function (for more details see the page of this wiki about [code structure](https://github.com/miknab/EuclidEmulator/wiki/IV)) which computes linear matter power spectra (notice that many functions in EuclidEmulator depend on `get_plin`).

## Environment
If you want to install EuclidEmulator on a machine, you must have write permission.

**Yes, I do have root access on my machine**<br/>
Awesome, everything should work out-of-the-box. In case it does not, please inform me about it with detailed descriptions of your machine, hardware, operating system etc.

**No, I do not have root access on my machine**<br/>
We recommend you to create a virtual environment (as this is a standard procedure in this situation). For instructions on how to do this we point you to [this](docs.python-guide.org/dev/virtualenvs) tutorial from ["The Hitchhiker's Guide to Python"](https://docs.python-guide.org). Scroll down to the section "Lower level: virtualenv" and follow the step-by-step instructions. 

Once you have created your virtual environment, enter it and activate it. Now you are all set to continue...

## Download
There are multiple ways to download EuclidEmulator

**Clone the GitHub repository**<br/>

**Download a zipped version of the repository **<br/>

**Download the master of the repository with `wget`**<br/>
## Configuration
