# EuclidEmulator
This repository contains the main source code of the EuclidEmulator, a fast and accurate tool to estimate the non-linear correction to the matter power spectrum.

Authors:   M. Knabenhans & J. Stadel<br/>
Date:      May 2018<br/>
Reference: Knabenhans et al., 2018, arXiv pre-print (submitted)<br/>

If you use EuclidEmulator in any way for a publication, please cite this paper.

STAY TUNED: A python wrapper for EuclidEmulator is currently being developped. It will facilitate the use of EuclidEmulator a lot. 

## Quick start
To compile the code run "make". An executable called "ee" will be created. To run the executable type 

./ee <&#969;<sub>b</sub>> <&#969;<sub>m</sub>> <n<sub>s</sub>> \<h\> <w<sub>0</sub>> <&#963;<sub>8</sub>> \<z\>

where the seven parameter correspond to the five standard &#923;CDM parameters, the DE equation of state parameter w<sub>0</sub> and redshift z. The first column of the produced output corresponds to the k-mode values at which the boost factor (given in the second column) is measured.

WE URGE EVERYONE TO READ AT LEAST THE SECTION ABOUT PITFALLS (see below).

## Description

