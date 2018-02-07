## Problems on startup

### Program terminates without printing any errors

Errors related to configuration parsing are printed to standard error (so they appear on the terminal when you run the program by hand). After the configuration file has been parsed successfully, all subsequent diagnostic messages are logged to system logger (syslog) by default - both in foreground mode (in order not to clutter the textual waterfalls) and in background mode (because there is no longer a terminal to be written to). So if the program ends, but no error message appears on the screen, it means that your config has been parsed successfully but there was an error at a later stage (like when the SDR device was about to be initialized). So to put it short: **read the logs** (see [[here|Running the program#logging]] for more info on where they go). Or rerun the program by hand with `-e` option to force logging to standard error.

### "Can't open device file /dev/vcio: No such file or directory"

You need to create `/dev/vcio` device node (it is used to access Broadcom Videocore GPU device). To do that, you need to know the correct major number. Older Raspbian kernels (before 4.0) used 100, newer ones use 249, so first check that:

```
pi@mypi:~$ grep vcio /proc/devices
249 vcio
```

This means `/dev/vcio` must be created with a major number of 249:

```
sudo mknod /dev/vcio c 249 0
```

In other case, substitute 249 with the number taken from `grep` output above.

### "Can't open device file /dev/vcio: No such device or address" or "mbox_property(): ioctl_set_msg failed: Inappropriate ioctl for device"

This means you have `/dev/vcio`, but its major number is probably wrong:

```
pi@mypi:~$ ls -l /dev/vcio
crw-rw---T 1 root video 100, 0 Jan  1  1970 /dev/vcio
```

This one was created with a major number of 100. `grep vcio /proc/devices` shows the correct number - if it's different, then delete it (`sudo rm /dev/vcio`) and create it again (see previous section).

### "Unable to enable V3D. Please check your firmware is up to date."

You are most likely going to see this if you have changed the default CPU:GPU memory split by setting `gpu_mem` to something lower than 64 MB. Check your `/boot/config.txt` and remove the `gpu_mem` setting altogether, if it's there. Then save the file and reboot the Pi.

## Problems on exit

### "rtlsdr_demod_write_reg failed with -1"

When terminating the program (eg. with ctrl+c) the program crashes with Segmentation fault or errors like these:

```
r82xx_write: i2c wr failed=-1 reg=1a len=1
r82xx_set_freq: failed=-1
rtlsdr_demod_write_reg failed with -1
rtlsdr_demod_read_reg failed with -7
```

This is a bug in libusb versions older than 1.0.17. Upgrade to a newer version.

