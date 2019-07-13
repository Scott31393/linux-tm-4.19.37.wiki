<h1>Install toolchain for Kernel 4.19.37 and U-Boot 2018-09</h1>


<h2>Install Required Packages</h2>

`$ sudo apt-get install build-essential linux-source bc kmod cpio flex cpio libncurses5-dev`

<h2>Get Toolchain Binary</h2>

<p>Go to Linaro release page: </p>

`https://releases.linaro.org/components/toolchain/binaries/latest-7/aarch64-linux-gnu/`

<p>Download toolchain archive</p>

`gcc-linaro-7.4.1-2019.02-i686_aarch64-linux-gnu.tar.xz`


<h2>Install the Toolchain</h2>

<p>Now extract under /opt folder and give the right permission</p>

`$ cd /opt`

`$ sudo chmod 777 gcc-linaro-7.4.1-2019.02-i686_aarch64-linux-gnu`

<p>Add these 2 export in ~/.bashrc file</p>

`$ gedit ~/.bashrc`

<p>Append:</p>

`#export ARCH=arm64` (remember for u-boot use ARCH=arm)

`#export CROSS_COMPILE=/opt/gcc-linaro-7.4.1-2019.02-i686_aarch64-linux-gnu/bin/aarch64-linux-gnu`

<h1>Compile Kernel and U-Boot</h1>

<h2>Compile Kernel</h2>

<p>Then in the root Kernel folder you can type for test.<p>

`$ git clone https://github.com/Scott31393/linux-tm-4.19.37.git`

`$ cd linux-tm-4.19.37`

`$ make bcm2837_defconfig`

`$ make -j16`


<h2>Compile U-Boot</h2>
<p>Modify ARCH=arm64 to ARCH=arm in ~/.bashrc, then in the root U-Boot folder you can type for test.</p>

`$ git clone https://github.com/Scott31393/u-boot-tm-2018.09.git`

`$ cd u-boot-tm-2018.09`

`$ make rpi_3_defconfig`

`$ make -j16`

