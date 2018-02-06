# Scan mode explained
Scan mode in RTLSDR-Airband resembles an analog scanner. It repeatedly cycles through a set of programmed channel frequencies and pauses when a signal is detected. Once the signal disappears, the squelch closes and scanning continues. Frequency switching is done by changing the device's center frequency, hence scanned frequencies can be arbitrarily far away from each other (there is no bandwidth restriction, like in multichannel mode). A single audio stream is produced out of all scanned frequencies.

Scanning speed in RTLSDR-Airband is currently hardcoded to 5 frequencies per second, which is a limitation induced by the current implementation of the demodulator. This may be improved in a future release.

# Channel configuration

`channels` is a list of channels to be received. A channel is a group of settings enclosed in braces `{ }`. When the device is working in scan mode, only one channel section is allowed in its config. If you configure more, you will get an error on startup.

## Syntax

```
channels: (
  {
    freqs = ( 126.3, 121.5, 128.225, 131.375 );
#   modulation = "am";
#   squelch = ...;  /* auto squelch */
# or
#   squelch = ( 75, -1, 100, 87 );
#   afc = 0;
    outputs: ( ... );
  }
);

```

## Settings description

* `freqs` (list of [[frequencies|General configuration file structure#specifying-frequency-values]], required) - this is the list of frequencies to be scanned.
* `modulation` (string, optional) - channel modulation, either "am" (the default) or "nfm". The latter is only available if NFM support has been enabled when building the program, otherwise you will get "unknown modulation" error on program start. Currently all scanned frequencies on a particular device must have the same modulation.
* `squelch` (integer or list of integers, optional) - this sets the squelch level. This is the same feature that you have in every analog scanner. When the signal level drops below this value, the squelch closes, ie. the signal gets muted. The default is auto, which works fine in most cases. See below for more details.
* `afc` (integer, optional) - automatic frequency correction. The default is 0 (off). When turned on (by putting a positive number here) it will attempt to switch to adjacent FFT bin in case when the signal power there is higher than in the FFT bin chosen for the configured channel frequency. Most probably you won't need this in practice.
* `outputs` (list, required) - a list of outputs where the produced audio is to be sent. There must be at least one output configured.

## Configuring squelch manually

In scan mode, squelch can be configured in two ways:

- `squelch = 50;` - this sets the squelch threshold to 50 for all scanned frequencies.
- `squelch = ( 75, -1, 100, 87 );` - this sets the squelch threshold separately for each scanned frequency. The order of threshold values is the same as the order of frequencies on the `freqs` list (of course the length of `squelch` list shall be no less than the length of `freqs`). A value of -1 means that auto squelch shall be used for this frequency.

Setting the squelch to 0 keeps the squelch open all the time (which is pretty useless in scan mode, as it will block the scanner forever).

Auto squelch usually works well enough. But if you really need to configure it manually, first set the threshold to 0 (which means the squelch is always open), run the program in the foreground (ie. with -f option) and observe signal levels in your channel on the textual waterfalls. Then guess the value which will work for your case. First try with the simpler variant (ie. common threshold value for each channel). Use the advanced variant only if the first one does not perform well.

Now you may want to read about:

* [[Configuring channels for multichannel mode]]

or jump straight to:

* Configuring outputs
  * [[Icecast|Configuring Icecast outputs]]
  * [[PulseAudio|Configuring PulseAudio outputs]]
  * [[Audio file|Configuring file outputs]]
  * [[Raw IQ file|Configuring rawfile outputs]]
