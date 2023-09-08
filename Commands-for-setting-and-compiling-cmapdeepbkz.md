## build

```sh
# download cmapdeepbkz
git clone https://github.com/nariaki3551/cmapdeepbkz.git
cd cmapdeepbkz
export CMAP_DEEPBKZ_ROOT=$(pwd)
mkdir -p usr/source

# (optional) install cmake (version 3.22.3)
cd $CMAP_DEEPBKZ_ROOT/usr/source/
wget https://github.com/Kitware/CMake/releases/download/v3.22.3/cmake-3.22.3.tar.gz
tar -xf cmake-3.22.3.tar.gz
cd cmake-3.22.3
./bootstrap --prefix=$CMAP_DEEPBKZ_ROOT/usr --parallel=4
make -j 4
make install

# install BOOST (version 1.75.0)
cd $CMAP_DEEPBKZ_ROOT/usr/source/
wget https://boostorg.jfrog.io/artifactory/main/release/1.75.0/source/boost_1_75_0.tar.gz
tar -xf boost_1_75_0.tar.gz

# install NTL (version 11.5.1)
cd $CMAP_DEEPBKZ_ROOT/usr/source/
wget https://libntl.org/ntl-11.5.1.tar.gz
tar -xf ntl-11.5.1.tar.gz
cd ntl-11.5.1/src
./configure PREFIX=$CMAP_DEEPBKZ_ROOT/usr
make -j 4
make install

# set CMAKE
CMAKE=$( [ -f "$CMAP_DEEPBKZ_ROOT/usr/bin/cmake" ] && echo "$CMAP_DEEPBKZ_ROOT/usr/bin/cmake" || echo "cmake" )

# install Eigen (version 3.4.0)
cd $CMAP_DEEPBKZ_ROOT/usr/source/
wget https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.gz
tar -xf eigen-3.4.0.tar.gz
cd eigen-3.4.0
mkdir build
cd build
$CMAKE .. -DCMAKE_INSTALL_PREFIX=$CMAP_DEEPBKZ_ROOT/usr
make install

# make cmaplap
cd $CMAP_DEEPBKZ_ROOT
mkdir build
cd build
$CMAKE .. -DCMAKE_CXX_COMPILER=mpicxx -DBOOST_DIR=$CMAP_DEEPBKZ_ROOT/usr/source/boost_1_75_0
make -j 4
```

## test

```sh
# shared memory version
./bin/fcmapdeepbkz settings/test.set storage/sample_mats/dim80.txt -sth 4
./bin/fcmapdeepbkz settings/test.set storage/sample_mats/dim100.txt -sth 4

# distributed memory version
mpirun -n 4 ./bin/paracmapdeepbkz settings/test.set storage/sample_mats/dim80.txt
mpirun -n 4 ./bin/paracmapdeepbkz settings/test.set storage/sample_mats/dim100.txt
```