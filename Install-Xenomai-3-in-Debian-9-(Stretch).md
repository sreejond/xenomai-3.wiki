# Install Xenomai-3 in Debian 9 (Stretch)
These documentation demonstrates how to build and install a Cobalt Core for Xenomai 3.0.5 in Debian 9. Although, up to this day Xenomai 3.0.6 is the latest version, but I found this version failed to build Linux kernel. So far best of my knowledge I know that a patch is available to fix that issue, but I choose to go with Xenomai 3.0.5 which is pretty straight forward.

Before going into the details prepare your machine by installing the following packages. Use `apt-get` or any package manager. But, you may not be able to find some of them using `apt-get`, try to download those packages from Debian package download section and install using `dpkg`.
```
gcc
make
autoconf
libtool
build-essential
fakeroot
kernel-package
libncurses5-dev
```

I installed a fresh Debian 9.4 (which ships with kernel 4.9.6) in a desktop machine with processor Intel i5-7500. I choose an ipipe patch 4.9.38 that is for a kernel version that’s close to the version your distribution ships with. The version of the linux kernel that I compiled is 4.9.38, which is close enough to installed Debian linux kernel 4.9.6.

Download the Linux kernel and Xenomai in same directory.

### Get Linux Kernel
```
wget https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.9.38.tar.gz 
tar xf linux-4.9.38.tar.gz
```
### Get Xenomai 3.0.5
```
wget https://xenomai.org/downloads/xenomai/stable/xenomai-3.0.5.tar.bz2
tar xf xenomai-3.0.5.tar.bz2
```
### Get Xenomai Patch
```
cd linux-4.9.38
wget https://xenomai.org/downloads/ipipe/v4.x/x86/ipipe-core-4.9.38-x86-4.patch
```
To apply Xenomai patch you need to know your machine architecture. `uname -m` command will give your machine architecture. In my case it's `x86_64`
### Apply Xenomai Patch
```
../xenomai-3.0.5/scripts/prepare-kernel.sh --arch=x86_64 --ipipe=ipipe-core-4.9.38-x86-4.patch
```
### Configure Kernel
```
make menuconfig
```