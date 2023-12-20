# Development plan

## SPECFEM2D
last update: December, 2023


| Feature | Priority | Timeline | Status | Version |
----------|----------|----------|------|-----|
| PML on GPU for elastic case  | medium | - | :thumbsup: | version 8.1 |
| poroelastic kernel / iterations / tools | medium | - | :zzz: |
| HTI & TTI kernels<p>from [Wenyong's modified version](https://github.com/PanIGGCAS/SeisElastic2D_1.1/blob/master/specfem2d/src/specfem2D/compute_kernels.f90) | medium | - | - |
| time-reversal simulation (by Zoe) | medium | 2023 | :cloud_with_rain: |
| higher-order time scheme symplectic | low | - | - |


### Version history
- version 8.1 (December 2023):<br>
Hom Nath Gharti, Daniel Peter, Eduardo Valero Cano
  * adds support for Q values in tomographic models
  * updates GPU support, OpenMP and test workflows
  * various code updates and improvements (noise simulations)


- version 8.0 (December 2022):<br>
Etienne Bachmann, Alexis Bottero, Bryant Chow, Paul Cristini, Rene Gassmoeller, Michael Gineste, Felix Halpaap, Dimitri Komatitsch, Matthieu Lefebvre, Qiancheng Liu, Qinya Liu, Zhaolun Liu, David Luet, Ryan Modrak, Christina Morency, Daniel Peter, Eric Rosenkrantz, Herurisa Rusmanugroho, Elliott Sales de Andrade, Eduardo Valero Cano, Zhinan Xie, Zhendong Zhang
  * various code improvements
  * GPU support
  * axisymmetric 2.5D simulations
  * external mesh merge arrays with internal material properties

***

### Issues

| Issue | Priority | Timeline | Status |
----------|----------|----------|------|
| -   | - | - | :zzz: |

***

## Continuous testing

[**Github Actions**](https://github.com/SPECFEM/specfem2d/actions)<br>
![Workflow](https://github.com/SPECFEM/specfem2d/actions/workflows/CI.yml/badge.svg)
<br>
OS: Linux (Ubuntu-latest 20.04, Ubuntu 16.04), MacOS (v10.15 Catalina)<br>
- for Pull requests:
  - make

[**Buildbot**](http://specfem2d-buildbot.princeton.edu/waterfall)<br>
OS: Linux (Springdale Linux release 6.10)<br>
compiler: GCC, Intel (v13.0), CUDA (v5.5)

- for Pull requests:
  - make  
  - make --with-mpi  
  - make --without-mpi
  - make --enable-double-precision
  - make --with-cuda=cuda5  
  - make (w/ Intel)
  - tests example simple_topography_and_also_a_simple_fluid_layer
  - tests default Par_file

- nightly builds:
  - simple_topography_and_also_a_simple_fluid_layer
  - axisymmetric_case_AXISYM_option
  - fluid_solid_external_mesh
  - LuoYang_fluid_solid_kernel


[**Travis-CI**](https://app.travis-ci.org/github/SPECFEM/specfem2d)<br>
[![Build Status](https://travis-ci.org/SPECFEM/specfem2d.svg?branch=devel)](https://travis-ci.org/SPECFEM/specfem2d)
<br>
- for Pull requests:
  - 30 different tests compile and run a limited number of timesteps
  - tests serial & MPI version
  - tests single & double precision & vectorization
  - tests NGLL 5
  - tests PML & Stacey
  - tests Newmark & LDDRK time scheme
  - tests axisymmetric & attenuation
  - tests acoustic, elastic & poroelastic media
  - tests initialfield Rayleigh & Rayleigh w/ crack
  - tests PSV & SH waves
  - tests noise simulation
  - tests NO_BACKWARD_RECONSTRUCTION
  - tests moving sources

[**Code coverage**](https://app.codecov.io/gh/SPECFEM/specfem2d)<br>
[![codecov](https://codecov.io/gh/SPECFEM/specfem2d/branch/devel/graph/badge.svg)](https://codecov.io/gh/SPECFEM/specfem2d)
<br>
  - integrated through travis tests
  - includes only CPU code tests

**Jenkins**<br>
OS: Linux (Ubuntu 16.04.7 LTS)<br>
compiler: GCC (v5.4.0), CUDA (v10.1)<br>
hardware: CPU Intel(R) Xeon(R) CPU E5-2680 v3, GPU Tesla K40c<br>

- for Pull requests:
  - make tests
  - example simple_topography_and_also_a_simple_fluid_layer
  - example axisymmetric
  - example Tape2007 GPU
  - example Tromp2005 kernel GPU
  - example moving_sources_acoustic GPU
  - example industrial_format_SEP GPU
  - example anisotropic GPU
  - example anisotropic_isotropic_model GPU
  - example check_amplitude_viscoelastic GPU

[**Azure**](https://dev.azure.com/danielpeter22/SPECFEM2D/_build)<br>
[![Azure Status](https://dev.azure.com/danielpeter22/SPECFEM2D/_apis/build/status/geodynamics.specfem2d?branchName=devel)](https://dev.azure.com/danielpeter22/SPECFEM2D/_build/latest?definitionId=6&branchName=devel)
<br>
OS: Ubuntu latest (20.04.3)

- for Pull requests:
  - compilation w/ GCC 7, 9 and 10
  - compilation w/ CUDA 10 and 11
  - example simple_topography_and_also_a_simple_fluid_layer

***


status  |legend|
--------|------|
:heavy_check_mark: | done |
:thumbsup: | agree, would be nice to have |
:wrench: | work in progress... |
:cloud_with_rain: | waiting for sunnier days |
:zzz: | hibernating |
