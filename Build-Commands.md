## Project Setup Guide

The following commands are being used in Dellinger automation scripts. Consider them as the build&install guideline:

### Before installation install required dependencies
```bash
sudo -E apt-get update
sudo -E apt-get upgrade -y
sudo -E apt-get install -y flex bison libssl-dev libcurl4-openssl-dev
```
### Run prebuild commands
```bash
autoreconf
./configure --prefix=$PWD/dellinger_build --without-restconf
```
### Run build commands
```bash
make -j4
```
### Install
```bash
sudo make install
```