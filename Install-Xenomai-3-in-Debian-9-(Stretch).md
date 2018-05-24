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
Following are the recommended configurations I have used to build the linux kernel.
```
# General setup
  --> Local version - append to kernel release: -xenomai-3.0.5
  --> Timers subsystem
      --> High Resolution Timer Support (Enable)
# Xenomai/cobalt
  --> Sizes and static limits
    --> Number of registry slots (512 --> 4096)
    --> Size of system heap (Kb) (512 --> 4096)
    --> Size of private heap (Kb) (64 --> 256)
    --> Size of shared heap (Kb) (64 --> 256)
    --> Maximum number of POSIX timers per process (128 --> 512)
  --> Drivers
    --> RTnet
        --> RTnet, TCP/IP socket interface (Enable)
            --> Drivers
                --> New intel(R) PRO/1000 PCIe (Enable)
                --> Realtek 8169 (Enable)
                --> Loopback (Enable)
        --> Add-Ons
            --> Real-Time Capturing Support (Enable)
# Power management and ACPI options
  --> CPU Frequency scaling
      --> CPU Frequency scaling (Disable)
  --> ACPI (Advanced Configuration and Power Interface) Support
      --> Processor (Disable)
  --> CPU Idle
      --> CPU idle PM support (Disable)
# Pocessor type and features
  --> Enable maximum number of SMP processors and NUMA nodes (Disable)
  --> Processor family
      --> Core 2/newer Xeon (if "cat /proc/cpuinfo | grep family" returns 6, set as Generic otherwise)
  --> Transparent Hugepage Support (Disable)
  --> Allow for memory compaction (Disable)
  --> Contiguous Memory Allocation (Disable)
  --> Allow for memory compaction
    --> Page Migration (Disable)
# Device Drivers
  --> Staging drivers
      --> Unisys SPAR driver support
         --> Unisys visorbus driver (Disable)
```
### Build Linux Kernel With ipipe Patch
```
CONCURRENCY_LEVEL=$(nproc) make-kpkg --rootcmd fakeroot --initrd kernel_image kernel_headers
```
If everything works fine after successful compilation there should be two .deb files: One starting with linux-headers and one starting with linux-image in the directory above the kernel source. These are the kernel image and header debian packages that you can use to install the real time kernel.

### Install Real Time Kernel
```
cd ..
sudo dpkg -i linux-headers-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb linux-image-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb
```
### Add User
```
sudo addgroup xenomai --gid 1234
sudo addgroup root xenomai
sudo usermod -a -G xenomai $USER
```
If the `addgroup` command fails (ex: GID xenomai is already in use), change it to a different random value.
### Edit GRUB and Reboot
```
sudo gedit /etc/default/grub
```
```
GRUB_DEFAULT=0
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_rc6=0 i915.enable_dc=0 noapic xenomai.allowed_group=1234"
GRUB_CMDLINE_LINUX=""
```
In `GRUB_CMDLINE_LINUX_DEFAULT` `i915.enable_rc6=0 i915.enable_dc=0 noapic` is added as I have an Intel HD Graphics integrated GPU, otherwise you can remove these.

Now, update GRUB and reboot.
```
sudo update-grub
sudo reboot
```
If everything works fine after successful reboot first make sure that you are running the cobalt kernel.
```
uname -a
# Should return Linux dipanjan 4.9.38-xenomai-3.0.5 #1 SMP Wed May 23 13:32:24 MDT 2018 x86_64 GNU/Linux
sudo dmesg | grep Xenomai
# [    0.650250] [Xenomai] scheduling class idle registered.
# [    0.650250] [Xenomai] scheduling class rt registered.
# [    0.650267] [Xenomai] SMI-enabled chipset found, but SMI workaround disabled
# [    0.650428] I-pipe: head domain Xenomai registered.
# [    0.651083] [Xenomai] allowing access to group 1234
# [    0.651123] [Xenomai] Cobalt v3.0.5 (Sisyphus's Boulder)
```
### Configure Xenomai and Install
```
cd xenomai-3.0.5
./configure --with-pic --with-core=cobalt --enable-smp --disable-tls --enable-dlopen-libs --disable-clock-monotonic-raw
sudo make CFLAGS="-no-pie" -j `nproc`
// Ref : http://xenomai.org/pipermail/xenomai/2017-July/037486.html
sudo make install
```
Practically `sudo make -j `nproc`` suppose to work, but in Xenomai 3.0.5 it fails for some strange reason. So, for time being adding `CFLAGS="-no-pie"` is the hack to solve this issue.
### Test Installation
In `/usr/xenomai/bin` directory there should be few test suits. Run `latency` to check the new installed kernel.
```
cd /usr/xenomai/bin/
sudo ./latency
```
Here's the output for i5 3.4GHz.
```
== Sampling period: 100 us
== Test mode: periodic user-mode task
== All results in microseconds
warming up...
RTT|  00:00:01  (periodic user-mode task, 100 us period, priority 99)
RTH|----lat min|----lat avg|----lat max|-overrun|---msw|---lat best|--lat worst
RTD|     -0.186|      0.151|      9.863|       0|     0|     -0.186|      9.863
RTD|     -0.271|      0.160|      9.802|       0|     0|     -0.271|      9.863
RTD|     -0.188|      0.138|      3.806|       0|     0|     -0.271|      9.863
RTD|     -0.244|      0.151|      4.939|       0|     0|     -0.271|      9.863
RTD|     -0.263|      0.160|      4.859|       0|     0|     -0.271|      9.863
RTD|     -0.263|      0.163|      5.300|       0|     0|     -0.271|      9.863
RTD|     -0.241|      0.158|      3.857|       0|     0|     -0.271|      9.863
RTD|     -0.213|      0.161|      7.338|       0|     0|     -0.271|      9.863
RTD|     -0.223|      0.163|      6.665|       0|     0|     -0.271|      9.863
RTD|     -0.184|      0.165|      4.908|       0|     0|     -0.271|      9.863
RTD|     -0.270|      0.154|      4.953|       0|     0|     -0.271|      9.863
RTD|     -0.293|      0.172|      7.052|       0|     0|     -0.293|      9.863
RTD|     -0.185|      0.160|      6.184|       0|     0|     -0.293|      9.863
RTD|     -0.253|      0.162|     19.118|       0|     0|     -0.293|     19.118
RTD|     -0.186|      0.139|      4.708|       0|     0|     -0.293|     19.118
RTD|     -0.300|      0.136|     18.064|       0|     0|     -0.300|     19.118
RTD|     -0.180|      0.263|      7.041|       0|     0|     -0.300|     19.118
RTD|     -0.173|      0.150|     17.989|       0|     0|     -0.300|     19.118
RTD|     -0.243|      0.148|      5.827|       0|     0|     -0.300|     19.118
RTD|     -0.243|      0.178|     10.513|       0|     0|     -0.300|     19.118
RTD|     -0.187|      0.180|      4.929|       0|     0|     -0.300|     19.118

```
That's all. Your machine is ready for real time.

Here are the list of documents that helped me to build my system.
* [Installing Xenomai 3.x](https://xenomai.org//installing-xenomai-3-x/)
* [Real-Time Programming with Xenomai 3 - Part 1: Installation and Basic Setup](https://www.ashwinnarayan.com/post/xenomai-realtime-programming/)
* [(Beta) Xenomai 3.0.5 on Ubuntu 14.04/16.04](http://rtt-lwr.readthedocs.io/en/latest/rtpc/xenomai3.html#get-the-linux-kernel)
* [Configuring for x86-based dual kernels](https://xenomai.org//2014/06/configuring-for-x86-based-dual-kernels/)
* [Troubleshooting a dual kernel configuration](http://www.xenomai.org/documentation/xenomai-3/html/TROUBLESHOOTING.COBALT/)