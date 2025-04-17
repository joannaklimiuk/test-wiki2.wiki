## Project Setup Guide

The following commands are being used in Dellinger automation scripts. Consider them as the build&install guideline:

### Before installation install required dependencies
```bash
sudo -E apt-get update
sudo -E apt-get upgrade -y
sudo -E apt-get install -y checkinstall gh groff autopoint autoconf flex bison automake libtool pkg-config groff-base gettext gettext-base gperf texinfo wget
```
### Run prebuild commands
```bash
cd src
autoreconf -i
./configure --prefix=$PWD/../dellinger_build
```
### Run build commands
```bash
cd src
make -j `nproc`
```
### Install
```bash
cd src
make install
```