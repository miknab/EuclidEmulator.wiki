## Prerequesites
The EuclidEmulator is so far written to work on Linux and MacOS. It has been tested with the following operating systems 

* Scientific Linux release 6.9 (on [zBox4 supercomputer](https://www.ics.uzh.ch/~stadel/doku.php?id=zbox:zbox4))
* SUSE Linux release 12.2 (on [PizDaint supercomputer](https://www.cscs.ch/computers/piz-daint/))
* Linux openSUSE LEAP 15.0
* macOS Sierra (10.12.6) 
* macOS High Sierra (10.13.6)

## Dependencies
The code depends on a couple of third party libraries. Some of them are needed in all cases (termed "REQUIRED"), some are optional in the sense that you can still use EuclidEmulator if they are not installed on your machine, but the functionality is severely reduced (basically to the core functionality of emulating the dark matter boost factor). We ***highly recommend*** to install all dependencies as only then the full power of EuclidEmulator can be exploited.

#### REQUIRED LIBRARIES
You need to have installed:

* GSL (GNU Scientific Library, https://www.gnu.org/software/gsl/), version 1.3 or higher
* CMake (https://cmake.org), version 3.5 or higher

Both packages should be available via the package managers APT and Homebrew. 

#### RECOMMENDED (BUT OPTIONAL) LIBRARIES
If you intend to build the python2 package, you further need the following set of third party libraries:

* Cython (https://github.com/cython/cython), version 0.27.3 or higher
* Numpy (tested version: 1.14.2)
* Scipy (tested version: 1.0.1)
* Pandas (tested version: 0.20.3)
* Contextlib (tested version: 0.5.5)
* CLASS (http://class-code.net) version 2.6.3 or higher

**NOTICE:** Both older and newer versions of the listed third party library might also work. If you find a required library that is missing in this list or if you successfully test this piece of software with some older version of a required library, please let me know such that I can update the documentation.

**REMARK ABOUT classy**: Without the python wrapper of CLASS (called "classy"), EuclidEmulator cannot execute the `get_plin` function (for more details see the page of this wiki about [code structure](https://github.com/miknab/EuclidEmulator/wiki/IV)) which computes linear matter power spectra (notice that many functions in EuclidEmulator depend on `get_plin`).

## Environment
If you want to install EuclidEmulator on a machine, you must have root access/system-wide write permission.

**Yes, I do have root access on my machine**<br/>
Awesome, everything should work out-of-the-box. In case it does not, please inform me about it with detailed descriptions of your machine, hardware, operating system etc.

**No, I do not have root access on my machine**<br/>
#### Option A (recommended)
We recommend you to create a virtual environment (as this is a standard procedure in this situation). For instructions on how to do this we point you to [this](https://docs.python-guide.org/dev/virtualenvs) tutorial from ["The Hitchhiker's Guide to Python"](https://docs.python-guide.org). Scroll down to the section "Lower level: virtualenv" and follow the step-by-step instructions. 

Once you have created your virtual environment, enter it and activate it. Now you are all set to continue...

#### Option B
(*NOTICE:* This approach involves some modifications of the installation scripts, i.e. you should first download the code --> go to [Download](<https://github.com/miknab/EuclidEmulator/wiki/II)-From-download-to-installation#Download>) and follow the instructions until you get redirected here!)

In case you do not want to work with virtual environments, you can alternatively download/clone the code (see below for a detailed description) and modify the `CMakeLists.txt` file inside either `wrapper2` and/or `wrapper3`. In this file you should look for the following line:

```cmake
set( PYTHON_MODULE_PATH "${PYEXPATH}/../lib/python${PYTHON_VERSION_MAJOR}.${PYTHON_VERSION_MINOR}/site-packages" )
```
This line makes sure that the _e2py_ module files are installed in the `site-packages` directory that actually belongs to the default python executable (which is stored inside `${PYEXPATH}`). Often, this is a system-wide installed version of python (for example on a computing cluster). However, as you don't have root access on your machine (if you do, you're reading the wrong paragraph), it is likely that you are not allowed to install the module files to that `site-packages` directory. In this case you can do the following:

1. Choose a directory you do have full access to, we call it `[userdir]`
2. Change the line above to 
```
set( PYTHON_MODULE_PATH "[path/to/userdir]" )
```
3. (Permanently) add `[userdir]` to your python path (e.g. by modifying your `.bashrc` file - and don't forget to source` it).
4. Continue with the build (go back to [Building and Installing the Code](<https://github.com/miknab/EuclidEmulator/wiki/II)-From-download-to-installation#building-and-installing-the-code >) )


## Download
There are multiple ways to download EuclidEmulator

**Clone the GitHub repository**<br/>
This approach is recommended if you want to stay up-to-date with the developments of EuclidEmulator from our side or if you want to contribute to it.

On the [main page](https://github.com/miknab/EuclidEmulator) of this repository you can hit the green "Clone or download" button. Fire up a command line terminal and enter 

```bash
   git clone https://github.com/miknab/EuclidEmulator
```

or similar with `ssh` instead of `https` (however, if you want to use `ssh` you need to sign in to GitHub). 

**Download a (g)zipped version of the repository** <br/>
In case a snap shot of the current version of EuclidEmulator is enough for you and you do not intend to stay up-to-date with the developments nor do you intend to push contributions, you can also download the repository.

Clicking on the green "Clone or download" button on the [main page](https://github.com/miknab/EuclidEmulator) of this repository you will see drop-down menu with a "Download ZIP" button. Click on it and the download starts.

Alternatively, you can download the `master` branch of the repository from your command line terminal via

```bash
   wget https://github.com/miknab/EuclidEmulator/archive/master.tar.gz
```

In both cases, extract the downloaded archive and enter it to continue.

## Building and Installing the Code
### Installing the python2 package _e2py_
Once you have downloaded the code (and, if necessary, extracted the archive), enter the directory called `wrapper`. 

*REMARK:* In case you work on a machine on which you do not have root access and you also do not want to work with virtual environments, *NOW* is the time for you to go through the steps explained above under [Option B](<https://github.com/miknab/EuclidEmulator/wiki/II)-From-download-to-installation#option-b>). When you're done, come back here and follow the subsequent steps.

**Step 1: create an out-of-build tree**<br/>
Inside it, create a directory for an out-of-source build of the code:

```bash
   mkdir build
```
Of course, you can name that directory whatever you like. Now enter this new "build" directory

```bash
   cd build
```

**Step 2: configure with CMake**<br/>
Next, perform the configuration using cmake:
```bash
   cmake [-DCMAKE_INSTALL_PREFIX=path/to/installation/directory] ..
```
The definition of a install prefix is optional if you have root access to the machine. If this is not the case, you should set the install prefix to a directory for which you have write access (if you followed our suggestion of creating a virtual environment, see [above](), you should provide the path to this very environment). In any case, make sure that in `path/to/installation/directory` there are the subdirectories `bin`, `lib`, `include` and `share`.

**Step 3: compile**<br/>
To compile the code, just type
```bash
   make
```

**Step 4: install**<br/>
To install it, type
```bash
   make install
```
or on a machine on which you have root access
```bash
   sudo make install
```
In case you have not configured the install prefix correctly in the configuration step, this step will not work and throw an error message like

```bash
   CMake Error at /path/to/EuclidEmulator/libeuc/build/cmake_install.cmake:41 (file):
   file INSTALL cannot copy file
   "/path/to/EuclidEmulator/libeuc/build/libeucemu.a" to
   "/usr/local/lib/libeucemu.a".
   Call Stack (most recent call first):
   cmake_install.cmake:82 (include)

   make: *** [Makefile:118: install] Error 1
```
In this case just `cd` out of your build directory, delete it, create it again (otherwise cmake will remember your old but wrong configuration settings), enter it and follow the steps 2 to 4 again with the correct settings. 

### Installing the command line interface (CLI) only
Once you have downloaded the code (and, if necessary, extracted the archive), enter the directory called `CLI`. 

The first four steps of the building and installing procedure are 100% identical to the one for the building and installation of the python package (see above). But there is an optional fifth step:

**Step 5: Add installation folder to `$PATH`**<br/>
*If you have root access, this step is probably not necessary (but you can double-check to be on the safe side)*.

In order to make your life easy you may want to add the installation folder to your `$PATH` by e.g. modifying your bashrc or bash_profile file accordingly. If you prefer not to do so, remember that you'll have to call the executable by providing the path every time, i.e. instead of just `ee` you would have to type `path/to/installation/directory/ee`.