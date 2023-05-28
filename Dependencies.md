## Mandatory dependencies

The following third-party software is required to compile RTLSDR-Airband,
regardless of used hardware platform:

* C++11-capable compiler (GCC, clang, AppleClang...)
* CMake
* GNU make
* pkg-config
* LAME MP3 encoding library
* libshout library
* libconfig library

To install these dependencies on an APT-based Linux distribution (Debian,
Raspbian, Ubuntu, etc), execute _**(NOTE: single quotes around libconfig++-dev so it isn't treated as a regular expression)**_:

```text
sudo apt-get install build-essential cmake pkg-config libmp3lame-dev libshout3-dev 'libconfig++-dev'
```

When using Raspberry Pi v1, v2 or v3, additionally install Broadcom VideoCore
GPU development headers and libraries:

```text
sudo apt-get install libraspberrypi-dev
```

On all platforms other than RPi v1, v2 and v3, FFTW library is required:

```text
sudo apt-get install libfftw3-dev
```

To install these dependencies on a Mac running homebrew, execute:

```text
brew install pkg-config lame libshout libconfig fftw
```

## Optional dependencies

You don't need all of these. Install only what's needed for the hardware you
have and features you want to use.

### SDR hardware drivers

#### RTLSDR dongles

These are handled by rtl-sdr library, which is packaged in most Linux
distributions. On a Raspbian/Debian/Ubuntu install it with:

```text
apt-get install librtlsdr-dev
```

or

```text
brew install librtlsdr
```


#### Mirics DVB-T dongles

These are handled by [libmirisdr-4](https://github.com/f4exb/libmirisdr-4). If
you have this type of hardware, you need to build it from source, as follows:

```text
cd
git clone https://github.com/f4exb/libmirisdr-4
cd libmirisdr-4
./build.sh
cd build
sudo make install
sudo ldconfig
```

#### Other SDRs

You need [SoapySDR](https://github.com/pothosware/SoapySDR) and a Soapy plugin
(driver) for your SDR. To install these, follow the instructions in [SoapySDR
wiki](https://github.com/pothosware/SoapySDR/wiki).

### Other optional features

#### PulseAudio output support

You need PulseAudio (of course):

```text
sudo apt-get install libpulse-dev
```

or

```text
brew install pulseaudio
```


***

When all dependencies are in place, proceed to [[compilation instructions|Compilation]].
