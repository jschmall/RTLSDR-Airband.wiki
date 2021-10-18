## Scan mode explained

Scan mode in RTLSDR-Airband resembles an analog scanner. It repeatedly cycles
through a set of programmed channel frequencies and pauses when a signal is
detected. Once the signal disappears, the squelch closes and scanning
continues. Frequency switching is done by changing the device's center
frequency, hence scanned frequencies can be arbitrarily far away from each
other (there is no bandwidth restriction, like in multichannel mode). A single
audio stream is produced out of all scanned frequencies.

Scanning speed in RTLSDR-Airband is currently hardcoded to 5 frequencies per
second, which is a limitation induced by the current implementation of the
demodulator. This may be improved in a future release.

## Channel configuration

First you have to set the device mode to `"scan"`, as shown below.

`channels` is a list of channels to be received. A channel is a group of
settings enclosed in braces `{ }`. When the device is working in scan mode,
only one channel section is allowed in its config. If you configure more, you
will get an error on startup.

### Syntax

```text
devices: ({
  mode = "scan";            # switches the device into scanning mode
  ...                       # other device settings
  channels: (
    {
      freqs = ( 126.3, 121.5, 128.225, 161.375 );
#     modulation = "am";
# or
#     modulation = ( "am", "am", "am", "nfm" );
#     afc = 0;
#     notch = 100.0;
#     notch_q = 10.0;
#     bandwidth = 8000;
      outputs: ( ... );
    }
  );
});
```

### Explanation of keywords

* `freqs` (list of [[frequencies|General configuration file structure#specifying-frequency-values]],
  required) - this is the list of frequencies to be scanned.
* `modulation` (string or a list of strings, optional) - channel modulation,
  either `am` (the default) or `nfm`. The latter is only available if NFM
  support has been enabled when building the program, otherwise you will get
  "unknown modulation" error on program start. When the modulation is specified
  as a string, it applies to all scanned frequencies. When it is a list of
  strings, it sets the modulation separately for every scanned frequency. In
  the latter case the order of the `modulation` list entries must be the same
  as the order of frequencies in the `freqs` list and both lists must be of the
  same length.
* `afc` (integer, optional) - automatic frequency correction. The default is 0
  (off). When turned on (by putting a positive number here) it will attempt to
  switch to adjacent FFT bin in case when the signal power there is higher than
  in the FFT bin chosen for the configured channel frequency. Most probably you
  won't need this in practice.
* `notch` (float or a list of floats, optional) - enables notch filter. This is
  useful for eliminating narrowband interference, for example CTCSS tones.
  Default: disabled. See [[Notch filter]] for more details.
* `notch_q` (float or a list of floats, optional) - configures the selectivity
  of the notch filter. The default is 10.0. See [[Notch filter]] for more
  details.
* `bandwidth` ([[frequency|General configuration file structure#specifying-frequency-values]]
  or a list of [[frequencies|General configuration file structure#specifying-frequency-values]],
  optional) - enables lowpass-filtering of the channelized I/Q signal (before
  demodulation). This might help in situations where neighboring channels are
  closely spaced and interfere with the channel of interest. See
  [[Limiting channel bandwidth]] for more details.
* `outputs` (list, required) - a list of outputs where the produced audio is to
  be sent. There must be at least one output configured.

Now you may want to read about:

* [[Configuring channels for multichannel mode]]

or jump straight to:

* Configuring outputs
  * [[Icecast|Configuring Icecast outputs]]
  * [[PulseAudio|Configuring PulseAudio outputs]]
  * [[Audio file|Configuring file outputs]]
  * [[Raw IQ file|Configuring rawfile outputs]]
