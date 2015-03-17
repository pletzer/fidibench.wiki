Welcome to the FiDiBench wiki!

### Overview 

Benchmarking high performance computers (HPC) can be challenging. Most benchmarks either involve code 
that is not representative of the types of physics and engineering codes that typically run on HPC, or they 
are overly complex, making it difficult to understand and interpret performance measurements.

FiDiBench aims at providing test code that lies somewhere in between on this spectrum. A finite difference
operation in applied to an N-dimensional field. The memory access patterns are similar to those 
found in finite difference, volume, or element codes. Yet the code is simple enough not to be affected 
by I/O or other perturbations. It does one thing and only one thing.

### Getting started 

You will need:

 * a c++ compiler
 * MPI
 * CMake 

to be installed on your system. 

On a UNIX system (eg Linux or Mac OS X), type

    cmake .
    make 

in the top directory.

### Examples

Currently the only test program is {{{laplacian}}}, which applies a finite difference Laplace stencil to input data. A N-dimensional domain decomposition is applied. For simplicity, the same number of cells is applied along each axis. The discretization stencil requires access to neighbouring cell values, these can be in the same sub-domain or reside on neighbouring sub-domains in which case data must be sent from a remote node to the local MPI rank. One-side "get" communication is utilized to to access the remote data. 

### Creating your own tests

# Final words



