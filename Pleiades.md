# Common steps

Use SGI's MPI implementation:

    module load mpi-sgi/mpt.2.11r13

# GCC-4.9.1
    module load gcc/4.9.1

## Zoltan
Starting from the directory where the tarballs were uncompressed:

    cd ~

Compile zoltan in a separate directory:

    mkdir zoltan-build
    cd zoltan-build

Prepare zoltan for compilation:

    ../Zoltan_v3.8/configure --prefix=$HOME/libraries/gcc/4.9.1/mpi-sgi/2.11r13/zoltan/3.8 --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong 

Compile:

    make -j 8

Install:

    make install

Clean up:

    cd ..
    rm -rf zoltan-build Zoltan_v3.8

## boost

    cd boost_1_57_0

Build the configuration/installation program:

    ./bootstrap.sh

Include support for mpi:

    echo "using mpi : : <find-shared-library>mpi ;" >> ./tools/build/src/user-config.jam

Configure and build:

    ./b2 -j 8

Install:

    ./b2 install --prefix=$HOME/libraries/gcc/4.9.1/mpi-sgi/2.11r13/boost/1.57.0  -j 8

Clean up:

    cd ..
    rm -rf boost_1_57_0

# Intel 2015.0.090

    module load comp-intel/2015.0.090

## Zoltan
Starting from the directory where the tarballs were uncompressed:

    cd ~

Compile zoltan in a separate directory:

    mkdir zoltan-build
    cd zoltan-build

Prepare zoltan for compilation:

    ../Zoltan_v3.8/configure --prefix=$HOME/libraries/intel/2015.0.090/mpi-sgi/2.11r13/zoltan/3.8 --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong 

Compile:

    make -j 8

Install:

    make install

Clean up:

    cd ..
    rm -rf zoltan-build Zoltan_v3.8

## boost

    cd boost_1_57_0

Build the configuration/installation program:

    ./bootstrap.sh

Include support for mpi:

    echo "using mpi : : <find-shared-library>mpi ;" >> ./tools/build/src/user-config.jam

Configure and build:

    ./b2 toolset=intel -j 8

Install:

    ./b2 toolset=intel install --prefix=$HOME/libraries/intel/2015.0.090/mpi-sgi/2.11r13/boost/1.57.0  -j 8

Clean up:

    cd ..
    rm -rf boost_1_57_0