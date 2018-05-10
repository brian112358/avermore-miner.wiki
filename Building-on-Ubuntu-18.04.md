The good news about a newer system, is that there is no need for AMD SDK anymore! Things are getting simpler.

Steps:

### 1. Install Ubuntu 18.04 and avermore-miner build dependencies
  ```
  sudo apt update
  sudo apt full-upgrade -y
  sudo apt install -y make build-essential software-properties-common curl wget git g++ binutils file zlib1g-dev libedit-dev automake autoconf dh-autoreconf opencl-headers libcurl4-openssl-dev pkg-config libtool libncurses5-dev ocl-icd-dev ocl-icd-opencl-dev ocl-icd-libopencl1 libpci-dev libvdpau1
  ```

### 2. Clone
  ```
  cd ~
  git clone https://github.com/brian112358/avermore-miner
  ```
### 3. Prepare for compilation

  * change dir to the cloned repository
  ```
  cd ~/avermore-miner
  ```
  * next steps are basically the same from the main README:
  ```
  git submodule update --init --recursive
  ./autogen.sh
  CFLAGS="-O2 -Wall -march=native -std=gnu99" ./configure --disable-adl # plus other options, if desired.
  ```

### 4. Build it
  ```
  make -j4 (to use 4 threads, adjust depending on your cpu cores number)
  ```

NOTE:

 It is interesting to see that you can clearly build sgminer without the AMD SDK. However, it is (still?) not possible to use it without the AMDGPU drivers (yet?)! You can see that `./sgminer -n` can't find anything. But, `ldd sgminer` will be fine (all dependencies there)!

 Worth to mention that, at first, it is linked to `/usr/lib/x86_64-linux-gnu/libOpenCL.so.1`.

 Maybe one day it will be possible to use 100% of open source software to mine with GPUs!

### 5. Install AMDGPU Drivers for Ubuntu 18.04 (PREVIEW)

Visit the following web page to download AMDGPU Drivers:

https://support.amd.com/en-us/kb-articles/Pages/Radeon-Software-for-Linux-18.20-Early-Preview-Release-Notes.aspx

  ```
  sudo dpkg --add-architecture i386 # Yes, AMD still use i386 in someplaces!  LOL
  cd ~
  tar xf ~/Downloads/amdgpu-pro-18.20-579836.tar.xz
  cd ~/amdgpu-pro-18.20-579836
  ./amdgpu-pro-install
  ./amdgpu-pro-install --opencl=legacy,pal
  ```

Research: I'm not sure if the last step is REALLY required (`--opencl=legacy,pal`) but, without it, the sgminer can't find the GPU! Without this step, the sgminer binary will not point to `/opt/amdgpu-pro/lib/x86_64-linux-gnu/libOpenCL.so.1`.

After a reboot, you can see that now, the `ldd sgminer` will show that the OpenCL link now points to `/opt/amdgpu-pro/lib/x86_64-linux-gnu/libOpenCL.so.1`.

### 

### 6. Run it
You can either run `make install` or you can run it from the build directory.
Sample script file to run the miner:
```
#!/bin/bash

export GPU_FORCE_64BIT_PTR=1
export GPU_MAX_HEAP_SIZE=100
export GPU_USE_SYNC_OBJECTS=1
export GPU_MAX_ALLOC_PERCENT=100
export GPU_SINGLE_ALLOC_PERCENT=100

ADDRESS="your address"
POOL="stratum+tcp://<pool.url>:<port>"
PASSWORD="x"
XINTENSITY="512"
THREADS="2"

./sgminer -k x16r -o $POOL -u $ADDRESS -p $PASSWORD -X $XINTENSITY --gpu-threads $THREADS
```
Experiment with different values for --xintensity like 256, 384, etc

Save it in a file, for instance `miner.sh`, make it executable (`chmod +x miner.sh`) and run it: `./miner.sh`


### Research and test more options about AMD drivers, open source drivers, Mesa, OpenCL, Vulkan and etc?

RADV vs AMDGPU vs AMDGPU-PRO vs AMDVLK, some insight about this:

https://www.phoronix.com/scan.php?page=article&item=radv-amdvlk-pro&num=2

*NOTE: There is an package from AMD repository that calls `opencl-amdgpu-pro-dev` but I didn't managed to build sgminer using it.*

*FINAL NOTE: This is experimental and I don't know if this is the best way to build sgminer on Ubuntu 18.04.*