Once you get sgminer stable, there are a few things you can try to increase your hashrate. The best way to tune your system is by trial and error. Start from a stable configuration, and add these settings one by one; if at any point your system becomes unstable (or the setting doesn't help your hashrate), then revert to the previous best config. Keep on mind that the hashrate of x16r varies a lot based on the particular algo order of the current block; you'll want to let your miner sit for at least ten minutes to get a (very) rough hashrate estimate.

Instead, you can add the `--benchmark` flag to the arguments to use a fixed algo order (running each algo once) so that hashrates are more stable. This is very useful for tuning settings to optimize your hashrate.

Before you try hand-tuning the parameters below, you can try using these scripts (which are different from the examples provided in the , then modifying the settings from there:

## Starting configs

Windows:
```
set GPU_FORCE_64BIT_PTR=0
set GPU_USE_SYNC_OBJECTS=1
set GPU_MAX_ALLOC_PERCENT=100
set GPU_SINGLE_ALLOC_PERCENT=100
set GPU_MAX_HEAP_SIZE=100

:: Set the pool, username, and port here. All three arguments are required.
sgminer.exe -k x16r -o stratum+tcp://pool.here:port -u user -p password -w 64 -g 2 -X 256
```

Linux:
```
#!/bin/bash
export GPU_FORCE_64BIT_PTR=1
export GPU_USE_SYNC_OBJECTS=1
export GPU_MAX_ALLOC_PERCENT=100
export GPU_SINGLE_ALLOC_PERCENT=100
export GPU_MAX_HEAP_SIZE=100
./sgminer -k x16r -o stratum+tcp://pool.here:port -u user -p password -w 64 -g 2 -X 256
```

## Settings to tune

### Setting xIntensity

The very first setting you should try tuning is the xIntensity. You can do so by changing the `-X 256` argument in the `sgminer` line of your `.bat` or `.sh` file. Typically, you want to increment the intensity slowly (by multiples of 64) until your hashrate no longer increases. Typically, the optimal intensity will be in the 128-1024 range. You can tell when the xIntensity is too high when the hashrate starts to fluctuate quickly even when in `--benchmark` mode.

### Multiple CPU Threads per GPU

Adding `-g 2` to the `sgminer` line will tell Avermore to use two CPU threads per GPU. This may increase your hashrate since it allows two CPU threads to queue kernels in parallel. You may need to lower the xIntensity to get this setting to work. Note that Avermore does not currently support more than 13 mining threads, so if you have more than 6 GPUs you can individually choose add up to 13 threads manually using e.g. `-g 2,2,2,2,2,1,1,1` if you have 8 cards.

### Setting worksize

Typically, setting worksize to be 64 is best (`-w 64`). However, you can try setting higher worksizes like `-w 128` or `-w 256`, which might work better for older cards.

### Tweaking BIOS

x16r and x16s use core a lot more than memory (i.e. opposite of ETH). Thus, if you've previously flashed an ETH BIOS tweak to your AMD card, you will want to revert to stock BIOS settings.

Once you're at stock settings, you can try (slightly) increasing the core speed, and decreasing the memory speed.

### Check your drivers

Some people have reported getting better hashrates on the [August 23 Blockchain](https://support.amd.com/en-us/kb-articles/Pages/Radeon-Software-Crimson-ReLive-Edition-Beta-for-Blockchain-Compute-Release-Notes.aspx) drivers over the regular gaming/video-optimized drivers. Consider testing them out if you haven't already.