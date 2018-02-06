# Multichannel mode explained
If you have ever used any graphical SDR console (like SDRSharp or GQRX) you already have an idea of how multichannel mode works. You tune the receiver to a particular center frequency and then you can observe a specific chunk of frequency spectrum all at once. The width of this chunk is equal to the sampling rate configured on the device. Once you have the waterfall running, you may click anywhere on it to listen to any narrowband channel that fits in the spectrum chunk that you see. RTLSDR-Airband does the same thing - except that it can simultaneously demodulate multiple narrowband channels and produce a separate audio stream for each one.

# Channel configuration

`channels` is a list of channels to be received. Each channel is a separate group of settings enclosed in braces `{ }`. As we are working in multichannel mode, you may define any number of channels you want.

## Syntax

```
channels: (
  {
    freq = 123.45;
#   modulation = "am";
#   squelch = ...;  /* auto squelch */
#   afc = 0;
    outputs: ( ... );
  }
);

```

Want more channels? Just repeat the braced section several times and separate individual sections with a comma, like this:

```
channels: (
  {
    freq = 123.45;
#   modulation = "am";
#   squelch = ...;  /* auto squelch */
#   afc = 0;
    outputs: ( ... );
  },
  {
    freq = 123.6;
#   modulation = "am";
#   squelch = ...;  /* auto squelch */
#   afc = 0;
    outputs: ( ... );
  }
# , .... more channels here
);
```

Remember, **do not** put a comma after the closing brace of the last channel. This is a syntax error.

## Settings description

* `freq` ([[frequency|General configuration file structure#specifying-frequency-values]], required) - this is the frequency of your channel of interest.
* `modulation` (string, optional) - channel modulation, either "am" (the default) or "nfm". The latter is only available if NFM support has been enabled when building the program, otherwise you will get "unknown modulation" error on program start.
* `squelch` (integer, optional) - this sets the squelch level. This is the same feature that you have in every analog scanner. When the signal level drops below this value, the squelch closes, ie. the signal gets muted. The default is auto, which works fine in most cases. If you really need to set this manually, first set it to 0 (which means the squelch is always open), run the program in the foreground (ie. with `-f` option) and observe signal levels in your channel on the textual waterfalls. Then guess the value which will work for your case.
* `afc` (integer, optional) - automatic frequency correction. The default is 0 (off). When turned on (by putting a positive number here) it will attempt to switch to adjacent FFT bin in case when the signal power there is higher than in the FFT bin chosen for the configured channel frequency. Most probably you won't need this in practice.
* `outputs` (list, required) - a list of outputs where the produced audio is to be sent. Each channel must have at least one output configured.

Now you may want to read about:

* [[Configuring channels for scan mode]]

Or if you don't need this, jump straight to:

* Configuring outputs
  * [[Icecast|Configuring Icecast outputs]]
  * [[PulseAudio|Configuring PulseAudio outputs]]
  * [[Audio file|Configuring file outputs]]
  * [[Raw IQ file|Configuring rawfile outputs]]
