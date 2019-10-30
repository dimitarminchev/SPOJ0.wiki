# Installation
This documents describes the SPOJ installation procedure.

## Contents
- Release Cycle
- Ubuntu 18.04 Long Term Support Installation
- Ubuntu 17.10 Installation
- Raspberry Pi Installation

## Release Cycle
Read the [Ubuntu Release Cycle](https://ubuntu.com/about/release-cycle) for end of support information about the Ubuntu Linux distributions. For example Ubuntu 18.04 end of life is Apr 2023.

## Ubuntu 18.04 Long Term Support Installation
- Download and Install [Ubuntu Server 18.04 Long Term Support](http://releases.ubuntu.com/18.04/ubuntu-18.04.3-live-server-amd64.iso.torrent)
- Log in and execute following lines:
```
git clone https://github.com/dimitarminchev/spoj0.git
cd spoj0
sudo ./spoj0-install.sh
```

### LAMP
- ubuntu 18.04 
- apache 2.4.29
- mysql 5.7.26
- php 7.2.17

### Ubuntu 18.04.2 Compilers
- gcc 7.4.0 
- javac 11.0.2
- mono 4.6.2.0


## Ubuntu 17.10 Installation
- Download and Install [Ubuntu 17.10.1 Server (32-bit)](https://www.ubuntu.com/download/alternative-downloads/)
- Enable **LAMP** and **OpenSSH** during installation
- Log in and execute following lines:
```
git clone https://github.com/dimitarminchev/spoj0.git
cd spoj0
sudo ./spoj0-install.sh
```

### Ubuntu 17.10 Compilers
- g++ 7.2.0
- javac 1.8.0_162
- mono 4.6.2

## Raspberry Pi Installation
- [Donwload Ubuntu for Raspberry Pi](https://wiki.ubuntu.com/ARM/RaspberryPi/)
- [Extract image with 7-zip](http://www.7-zip.org/)
- [Burn image to SD card with Etcher](http://etcher.io/) 
- Log in and execute following lines:
```
git clone https://github.com/dimitarminchev/spoj0.git
cd spoj0
sudo ./spoj0-install.sh
```