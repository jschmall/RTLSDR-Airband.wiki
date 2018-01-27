# Mandatory dependencies
The following third-party software is required to compile RTLSDR-Airband:

 * GNU C++ compiler
 * GNU make
 * LAME mp3 encoder
 * libshout library
 * libconfig library

On a Raspberry Pi:

 * Broadcom VideoCore GPU development headers and libraries

On platforms other than Raspberry Pi:

 * FFTW library

To install mandatory dependencies under Raspbian, use this command:

```
sudo apt-get install build-essential libmp3lame-dev libshout3-dev libconfig++-dev libraspberrypi-dev
```

Same thing, but on a x86/x86_64 machine with Debian or Ubuntu:

```
sudo apt-get install build-essential libmp3lame-dev libshout3-dev libconfig++-dev libfftw3-dev
```

# Optional dependencies
You don't need all of these. Install only what's needed for the hardware you have and features you want to use.

## SDR hardware drivers

### RTLSDR dongles

These are handled by rtl-sdr library, which is packaged in most Linux distributions. On a Raspbian/Debian/Ubuntu install it with:

```
apt-get install librtlsdr-dev
```

### Mirics DVB-T dongles

These are handled by [libmirisdr-4](https://github.com/f4exb/libmirisdr-4). If you have this type of hardware, you need to build it from source. First, you need Git client and cmake:

```
sudo apt-get install git cmake
```

Then proceed as follows:

```
cd
git clone https://github.com/f4exb/libmirisdr-4
cd libmirisdr-4
./build.sh
cd build
sudo make install
sudo ldconfig
```

### Other SDRs

You need [SoapySDR](https://github.com/pothosware/SoapySDR) and a Soapy plugin (driver) for your SDR. To install these, follow the instructions in [SoapySDR wiki](https://github.com/pothosware/SoapySDR/wiki). 

## Other optional features

### PulseAudio output support

You need PulseAudio (of course):

```
sudo apt-get install libpulse-dev
```

***

When all dependencies are in place, proceed to [[compilation instructions|Compilation]].