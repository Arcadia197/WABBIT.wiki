In order to build successfully, the compiler needs access to all available package locations at any time. Here is a list ensuring all environment variables are set and loaded. Make sure to adapt every `[insert]` by the appropriate location.

``` shell
# BLAS AND LAPACK
export WABBIT_BLAS_ROOT=[insert]
export WABBIT_LAPACK_ROOT=[insert]
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${WABBIT_BLAS_ROOT}:${WABBIT_LAPACK_ROOT}

# OpenMPI
export WABBIT_OPENMPI_INSTALL=[insert]
export PATH=${PATH}:${WABBIT_OPENMPI_INSTALL}/bin
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${WABBIT_OPENMPI_INSTALL}/lib:${WABBIT_OPENMPI_INSTALL}/lib64

# HDF5
export HDF_ROOT=[insert]
export HDF_SOURCE=${HDF_ROOT}/..  # if configured with $PWD/install
LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${HDF_ROOT}/lib:${HDF_ROOT}/lib64
LD_RUN_PATH=${LD_LIBRARY_PATH}

# WABBIT Python Tools
export WABBIT_PT_ROOT=[insert]
export PATH=${PATH}:${WABBIT_PT_ROOT}
```

## Loading prerequisites using modules
Environment Modules is a package to quickly load and unload libraries. Following is a short description to set up modules and the necessary modulefiles in order to setup a working implementation for WABBIT.

*In process*