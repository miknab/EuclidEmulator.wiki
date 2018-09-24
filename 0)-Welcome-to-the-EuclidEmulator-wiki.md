This repository contains the main source code of the EuclidEmulator, a fast and accurate tool to estimate the non-linear correction to the matter power spectrum.

Authors:   M. Knabenhans & J. Stadel<br/>
Date of last update:      September 2018<br/>
Reference: Knabenhans et al., 2018, arXiv pre-print: https://arxiv.org/abs/1809.04695, submitted to MNRAS<br/>

If you use EuclidEmulator in any way for a publication, please cite this paper.

# Abstract
EuclidEmulator is a tool for rapid and accurate estimation of the
non-linear correction ("boost factor" or short "boost") to the dark
matter power spectrum. It is based on a spectral decomposition technique
(called "sparse polynomial chaos expansion", SPCE) and estimates the 
boost at an accuracy level of a fraction of a percent in the entire allowed
redshift and wavenumber range.

An estimate of a full non-linear power spectrum is obtained by
multiplying the emulated boost with a linear power spectrum computed
by a Boltzmann code. While in principle both, CAMB or CLASS, can be used to
compute the linear spectrum, the python package _e2py_ sofar only supports
CLASS.
As a result, the linear regime of the non-linear power spectrum is quasi 
perfect and effects not captured by Newtonian gravity of dark matter (such as
super-horizon damping or baryonic clustering) are accounted for to first order on
all scales.

For more details we refer to publication.

The following wiki explains how to download, install and work with EuclidEmulator.

# Contact information
If you have any question related to this work, please contact me via email (mischak@physik.uzh.ch). 