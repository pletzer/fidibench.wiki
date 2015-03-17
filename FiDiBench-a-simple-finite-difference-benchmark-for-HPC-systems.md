Welcome to FiDiBench!

### Overview 

Benchmarking high performance computers (HPC) can be challenging. Most benchmarks either involve code 
that is not representative of the types of physics and engineering codes that typically run on HPC, or they 
are overly complex, making it difficult to understand and interpret performance measurements.

FiDiBench aims at providing test code that lies somewhere in between on this spectrum. A finite difference
operation in applied to an N-dimensional field. The memory access patterns are therefore similar to those 
found in finite difference, volume, or element codes. Yet the code is simple enough not to be affected 
by I/O or other perturbations. It does one thing and only one thing.

### Getting started 

You will need:

 * a C++ compiler
 * MPI
 * CMake 

to be installed on your system. 

On a UNIX system (eg Linux or Mac OS X), type

    cmake .
    make 

in the top directory.

### Examples

Currently the only test program is **laplacian**, which applies a finite difference Laplace stencil to periodic, input data (the N-tensor product of sine waves). A N-dimensional, periodic domain decomposition is applied. For simplicity, the same number of cells is applied along each axis. The discretization stencil requires access to neighbouring cell values, these can be in the same sub-domain or reside on neighbouring sub-domains in which case data must be sent from a remote node to the local MPI rank. One-side "get" communication is utilized to to access the remote data. 

To run the test type

    mpiexec -n <numProcs> ./laplacian

which will run a default case using 8000 cells in two dimensions. 

The number of cells and dimensions can be adjusted, type 

    ./laplacian -h 

for a full list of options.

The following picture was obtained by running 

    mpiexec -n 8 ./laplacian -numCells 128 -numDims 3 -vtk

![2x2x2 domain decomposition](https://github.com/pletzer/fidibench/tree/master/pictures/128Cube.png)

![](https://github.com/github/training-kit/blob/master/images/professortocat.png)
![](https://github.com/pletzer/fidibench/blob/master/pictures/EightProcs128Cube.png)

### Creating your own tests

FiDiBench makes it easy to add new tests based on different stencils. In principle, the user defines the stencil by filling in an std::map object in the driver and the size of the halo windows will adjust automatically, although this part of the code has gone through very little testing at this point. Please send requests for help (pletzer at psu dot edu) if you encounter issues.



