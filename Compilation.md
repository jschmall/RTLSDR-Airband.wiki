# Get the code

You may either go for a stable release (these are quite well tested) or the latest
development code from Git repository (which has all the cutting-edge features and
bugs as well). New code always goes to the unstable branch first before it is
merged into master branch and a release is made.

To download a release tarball, go to [[https://github.com/szpajder/RTLSDR-Airband/releases]] ,
get the latest one and unpack it. Example:

```
cd
wget -O RTLSDR-Airband-2.5.0.tar.gz https://github.com/szpajder/RTLSDR-Airband/archive/v2.5.0.tar.gz
tar xvfz RTLSDR-Airband-2.5.0.tar.gz
cd RTLSDR-Airband-2.5.0
```

If you otherwise prefer to run the latest development code, then do this instead:

```
cd
git clone https://github.com/szpajder/RTLSDR-Airband.git
cd RTLSDR-Airband
git checkout unstable
```

# Compile the program

The build process is controlled with environment variables passed to the `make` program.
Build options are specified before or after `make` command. Just type:

```
make help
```

to list all available build options. Currently the only mandatory option is `PLATFORM`,
which sets the hardware platform you are building for (but there are also a few other
options which you might want to enable, so read on). `PLATFORM` setting enables
hardware-specific code optimizations (like offloading FFT calculation to the Broadcom
VideoCore IV GPU on a Raspberry Pi).

Example: to compile RTLSDR-Airband for Raspberry Pi version 1, type:

```
make PLATFORM=rpiv1
```

This enables VideoCore IV GPU support together with some code optimized for ARMv6 CPU.

All supported `PLATFORM` values:

* `rpiv1` - Raspberry Pi version 1 (ARMv6 CPU, Broadcom VideoCore IV GPU)
* `rpiv2` - Raspberry Pi version 2 or 3 (ARMv7 CPU, Broadcom VideoCore IV GPU)
* `armv7-generic` - ARMv7-based platforms, no VideoCore IV GPU (eg. Cubieboard)
* `armv8-generic` - 64-bit ARM platforms, no VideoCore IV GPU (eg. Raspberry Pi version 4, Odroid C2)
* `x86` - x86 or x86_64 PC, Linux
* `x86-freebsd` - x86 or x86_64 PC, FreeBSD (probably you need to use `gmake` instead of `make`)

**Note:** every time you decide to recompile RTLSDR-Airband for a different platform or with a different set of optional features, you must clean the previous build first:

```
make clean
```

# Enable or disable optional features

To enable additional features, just add respective options to the `make` command.

## SDR hardware support

RTLSDR support is enabled by default. If you do not use it, you may disable it by switching `WITH_RTLSDR` variable to 0:

```
make PLATFORM=<your_platform> WITH_RTLSDR=0
```

Support for other SDRs is disabled by default. Available options are:

* `WITH_MIRISDR=1` - enables Mirics DVB-T dongle support via libmirisdr-4
* `WITH_SOAPYSDR=1` - enables all SDRs supported by SoapySDR library

## NFM demodulation

By default only AM demodulation is enabled. This is enough to listen to VHF airband channels. If you want
to use RTLSDR-Airband to monitor other things, like rail frequencies or public services, you need NFM support.

* `NFM=1` - enables NFM demodulation support

**Warning:** Enabling NFM incurs performance penalty, both for AM and NFM. On a modern PC it is negligible,
but on low-performance platforms (like Raspberry Pi) it may be significant, especially when several dongles
and many channels are configured. Therefore do not enable NFM if you do not plan to use it.

## PulseAudio output support

* `PULSE=1` - enables support for PulseAudio outputs

# Install the program

After RTLSDR-Airband is built, install it:

```
sudo make install
```

On FreeBSD it's a little different:

```
PLATFORM=x86-freebsd gmake install
```

The binary will be installed to `/usr/local/bin/rtl_airband`. The default configuration file will be installed to `/usr/local/etc/rtl_airband.conf` (but don't worry, if you already have your customized config there, it won't get overwritten). As there is no default configuration which works for everyone, you have to customize it first, so head on to [[Configuration essentials]].