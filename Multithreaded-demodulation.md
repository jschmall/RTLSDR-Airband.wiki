By default, demodulation work for all devices is done in a single thread, which is fine in most situations. When using multiple devices (especially with high sample rates) this may saturate the CPU core on which the demodulation thread is running. This will show up as choppy audio (dropouts). Multithreaded demodulation might help in this case.

To enable it, toggle the `multiple_demod_threads` global boolean option:

```
multiple_demod_threads = true;
```

**Note**: This feature is not available when running the program on a Raspberry Pi with GPU support enabled (ie. with `PLATFORM=rpiv1` or `rpiv2`) - the program will refuse to start and throw an error:

```
Using multiple_demod_threads not supported with BCM VideoCore for FFT.
```

You have to recompile the program with `PLATFORM=armv7-generic` to make use this feature. See [[Compilation]] section for details.
