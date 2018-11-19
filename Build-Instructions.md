# AmityCoin Build Instructions

Please click on your suitable operating system to expand your specific build instructions.

<details>
    <summary><i>Ubuntu/Debian</i></summary>

#### Debian/Ubuntu based Linux instructions

##### Prerequisites

-Required Packages: boost 1.55 or higher, rocksdb, gcc 4.9 or higher, g++ 4.9 or higher, git, python, cmake and make.

-One liner to install dependencies: `sudo apt-get install python-dev git cmake libboost-all-dev gcc g++ build-essential -y`

This will install the required dependencies to continue.

#### Building

Run the below commands to build

- `git clone https://github.com/CalexCore/AmityCoin.git`
- `cd AmityCoin`
- `mkdir build && cd $_`
- `cmake ..`
- `make`

</details>

<details>
    <summary><i>MacOS</i></summary>

#### Mac

##### Prerequisites

- Install [cmake](https://cmake.org/). Please see [here](https://stackoverflow.com/questions/23849962/cmake-installer-for-mac-fails-to-create-usr-bin-symlinks) if you are having issues using `cmake` from the terminal after installing.
- Install the [boost](http://www.boost.org/) libraries. Either compile boost manually or run `brew install boost`.
- Install XCode and Developer Tools.

#### Building

- `git clone https://github.com/CalexCore/AmityCoin.git`
- `cd AmityCoin`
- `mkdir build && cd $_`
- `cmake ..` or `cmake -DBOOST_ROOT=<path_to_boost_install> ..` when building
  from a specific boost install. If you used brew to install boost, your path is most likely going to be `/usr/local/include/boost.`
- `make`

The binaries you just built will be located in the `./src` directory after completing compilation.

You can run `./src/AmityCoind` and the daemon will fire up and begin to sync with the Network. Please not that depending on how large the Blockchain is this may take some time.

</details>

<details>
    <summary><i>Windows 10</i></summary>

#### Windows 10

#### Prerequisites

- The first step is installing [Visual Studio 2017 Community Edition](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15&page=inlineinstall)
- When installing Visual Studio, it is **required an imperitive** that you install **Desktop development with C++** and the **VC++ v140 toolchain** when selecting features during setup. If you do not do this your build will fail. The option to install the v140 toolchain is found by expanding the "Desktop development with C++" option on the right. This item will be called something like `VC++ 2015.3 v14.00 (v140) toolset for desktop`
- The next step is installing [Boost 1.59.0](https://sourceforge.net/projects/boost/files/boost-binaries/1.59.0/), make sure you download the installer for MSVC 14.

</details>

<details>
    <summary><i>CentOS</i></summary>

#### CentOS

##### Installing Dependencies

Before we can build/download the project, we will need to install the dependecies. Below are some short summarization to install them using the terminal on _CentOS_. If you already installed one of them feel free to skip.

###### CMake

```bash
sudo yum remove cmake -y
wget https://cmake.org/files/v3.6/cmake-3.6.2.tar.gz
wget https://cmake.org/files/v3.12/cmake-3.12.4.tar.gz
tar -zxvf cmake-3.6.2.tar.gz
cd cmake-3.6.2
sudo ./bootstrap --prefix=/usr/local
sudo make install
vi ~/.bash_profile
PATH=/usr/local/bin:$PATH:$HOME/bin
cmake --version
cmake version 3.6.2
```

###### GCC
```bash
sudo yum install centos-release-scl
sudo yum install devtoolset-7-gcc*
scl enable devtoolset-7 bash
```

###### GIT
```bash
yum install git
```

###### Boost

```bash
yum install python-devel
yum install bzip2-devel
yum install zlib-devel

wget https://cfhcable.dl.sourceforge.net/project/boost/boost/1.65.1/boost_1_65_1.tar.gz
tar -xzf boost_1_65_1.tar.gz
cd boost_1_65_1

./bootstrap.sh --prefix=/opt/boost
./b2 --prefix=/usr --with=all
./b2 install --prefix=/usr --with=all

mkdir build
cd build

cmake ..
make
```

#### Downloading AmityCoin

Next we can download the current _AmityCoin_ project. Stay in your terminal and execute the following command.

```bash
git cone -b master --single-branch https://github.com/CalexCore/AmityCoin.git
```

##### Building AmityCoin

Now we are ready to build. We will switch into the _AmityCoin_ project and create a binary version.

```bash
mkdir -p AmityCoin/.build
cd AmityCoin/.build
cmake ..
make
# Optional make -j <number_of_threads>
```

If all worked out you successfully built _AmityCoind_. Binaries are located in `./AmityCoin/.build/source`. Thus in order to execute them switch to the source folder.

```bash
cd source
./AmityCoind #deamon
./zedwallet  #wallet
./miner      # miner
```

##### Installing AmityCoin
In order to start _AmityCoin_ wherever you want you will need to install this, assuming you are still within the build directory `./AmityCoin/.build`, start the install script using
```
sudo make install
```
. Now you can user _AmityCoin_ from your terminal wherever you are.

</details>

#### Thanks
Cryptonote Developers, Bytecoin Developers, Monero Developers, Forknote Project, The Turtlecoin Project, Nerva Developers, AmityCoin, arbourp 