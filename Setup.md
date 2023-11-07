# Get cpp-xpx-chain-sdk
```shell
git clone https://github.com/proximax-storage/cpp-xpx-chain-sdk.git
cd cpp-xpx-chain-sdk
git submodule update --init --recursive --remote
```

## Build for Windows
### Install CMake
* Download the latest version of CMake from [here](https://cmake.org/download/)
* Add C:\Program Files\CMake\bin to PATH in system variables

### Install Conan
* Download Conan from [here](https://conan.io/downloads.html)
* Add C:\Program Files\Conan\conan to PATH in system variables

### Install MinGW-W64
* Download MSVCRT runtime GCC 12.1.0 version from [here](https://winlibs.com/)
* Extract the zip file to C: drive
* Add C:\mingw64\bin to PATH in system variables

### Build cpp-xpx-chain-sdk
* Change directory to cpp-xpx-chain-sdk and run the following in Command Prompt as administrator:
```shell
mkdir build
cd build
cmake -G "MinGW Makefiles" ..
mingw32-make -j 6
```
**IMPORTANT**: If default build profile does not exist, enter the command below and try building it again:
```shell
conan profile detect
```

## Build for Linux
### Update Conan
```shell
pip install conan --upgrade
```

### Update conancenter
```shell
conan remote add conancenter https://center.conan.io
```

### Build cpp-xpx-chain-sdk
* Change directory to cpp-xpx-chain-sdk and run the following in terminal:
```shell
mkdir build
cd build
cmake ..
make -j 4
sudo make install
```

## Usage
Use the following command to find shared or static version of XPX-CHAIN-SDK library built:
```cmake
find_package(cpp-xpx-chain-sdk)
```

or

```cmake
find_package(cpp-xpx-chain-sdk-static)
```