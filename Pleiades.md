# Common steps

Use SGI's MPI implementation:

    module load mpi-sgi/mpt.2.12r26

# GCC-5.3.0
    module load gcc5

## Zoltan
Starting from the directory where the tarballs were uncompressed:

    cd ~

Compile zoltan in a separate directory:

    mkdir zoltan-build
    cd zoltan-build

Prepare zoltan for compilation:

    ../Zoltan_v3.83/configure --prefix=$HOME/libraries/zoltan/3.83/gcc/5.3.0/mpi-sgi/2.12r26 --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong

Compile:

    make -j 8

Install:

    make install

Clean up:

    cd ..
    rm -rf zoltan-build Zoltan_v3.83

## boost

    cd boost_1_69_0

Build the configuration/installation program:

    ./bootstrap.sh

Include support for mpi:

    echo "using mpi : mpicxx : <find-shared-library> ;" >> ./tools/build/src/user-config.jam

Configure and build:

    ./b2 -j 8

Install:

    ./b2 install --prefix=$HOME/libraries/boost/1.69.0/gcc/5.3.0/mpi-sgi/2.12r26 -j 8

Clean up:

    cd ..
    rm -rf boost_1_69_0

# Intel 2016.2.181

    module load comp-intel/2016.2.181

## Zoltan
Starting from the directory where the tarballs were uncompressed:

    cd ~

Compile zoltan in a separate directory:

    mkdir zoltan-build
    cd zoltan-build

Prepare zoltan for compilation:

    ../Zoltan_v3.83/configure --prefix=$HOME/libraries/zoltan/3.83/intel/2016.2.181/mpi-sgi/2.12r26 --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong

Compile:

    make -j 8

Install:

    make install

Clean up:

    cd ..
    rm -rf zoltan-build Zoltan_v3.83

## boost

    cd boost_1_69_0

Build the configuration/installation program:

    ./bootstrap.sh

Include support for mpi:

    echo "using mpi : mpicxx : <find-shared-library> ;" >> ./tools/build/src/user-config.jam

Configure and build:

    ./b2 toolset=intel -j 8

Install:

    ./b2 toolset=intel install --prefix=$HOME/libraries/boost/1.69.0/intel/2016.2.181/mpi-sgi/2.12r26 -j 8

Clean up:

    cd ..
    rm -rf boost_1_69_0