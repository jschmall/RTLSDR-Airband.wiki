# Mandatory dependencies
The following third-party software is required to compile RTLSDR-Airband. Raspbian package names are given in parentheses:
 * GNU C++ compiler (build-essential)
 * GNU make (build-essential)
 * LAME (libmp3lame-dev)
 * libshout (libshout3-dev)
 * libconfig (libconfig++-dev)

If building on a Raspberry Pi:

 * Broadcom VideoCore GPU development headers and libraries (libraspberrypi-dev)

otherwise:

 * FFTW library (libfftw3-dev)

All of these are packaged in most Linux distributions.

# Optional dependencies
You don't need all of these. Install only what's needed for features which you want to use.

## SDR drivers

For RTLSDR dongles:

 * rtl-sdr library (librtlsdr-dev)

For Mirics DVB-T dongles:

 * [libmirisdr-4](https://github.com/f4exb/libmirisdr-4)

For other SDRs:

 * [SoapySDR](https://github.com/pothosware/SoapySDR)
 * Soapy plugin for your SDR. Check out [SoapySDR wiki](https://github.com/pothosware/SoapySDR/wiki) for a list of supported devices and links to plugin download pages ("Modules" section in the sidebar).

## Other optional features

For PulseAudio output support:

 * PulseAudio (libpulse-dev)
