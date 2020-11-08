By default, demodulation work for all devices is done in a single thread, which is fine in most situations. When using multiple devices (especially with high sample rates) this may saturate the CPU core on which the demodulation thread is running. This will show up as choppy audio (dropouts). Multithreaded demodulation might help in this case.

To enable it, toggle the `multiple_demod_threads` global boolean option:

```
multiple_demod_threads = true;
```
