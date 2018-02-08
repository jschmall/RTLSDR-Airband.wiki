Squelch in RTLSDR-Airband is the same feature that you have in every analog scanner. When the signal level drops below a certain value, the squelch closes, ie. the signal gets muted.

RTLSDR-Airband uses automatic squelch by default. It constantly estimates the noise floor level in each channel and opens when the signal level exceeds the noise level estimate by a factor of 3. For proper operation it requires each channel to have a period of silence every now and then (and it means radio silence, not mike silence - if the carrier is being transmitted, it's not a silence, even if nobody is speaking).

This approach works fine for most cases. However there are channels which transmit continuously, like ATIS (automatic airport information) or AWOS (weather information). If these are your channels of interest, you might find it necessary to set squelch manually. The `squelch` option in the respective channel section does exactly this.

## Multichannel mode

```
channels: (
  {
    freq = 123.00;
    squelch = 30;
    outputs: ( ... );
  },
  ...
);
```

Setting the squelch to 0 keeps the squelch open all the time.

## Scan mode

```
channels: (
  {
    freqs = ( 126.3, 121.5, 128.225, 131.375 );
    squelch = 30;
# or...
    squelch = ( 75, -1, 100, 87 );
    outputs: ( ... );
  },
  ...
);
```

In scan mode, squelch can be configured in two ways:

* `squelch = 50;` - this sets the squelch threshold to 50 for all scanned frequencies.
* `squelch = ( 75, -1, 100, 87 );` - this sets the squelch threshold separately for each scanned frequency. The order of threshold values is the same as the order of frequencies on the `freqs` list (of course the length of squelch list shall be no less than the length of freqs). A value of -1 means that auto squelch shall be used for this frequency.

Setting the squelch to 0 keeps the squelch open all the time (which is pretty useless in scan mode, as it will block the scanner forever).

## How to find the proper squelch value

When working in multichannel mode, first set the threshold to 0 (squelch always open), [[run the program in the foreground|Running the program#running-in-foreground]] and observe signal level in your channel on the textual waterfall. Then guess the value which will work for your case (of course it should be lower than the typical signal level in the channel) and put it in the config file.

In scan mode you can't set the squelch to 0, as it will block the scanner, so use trial and error to find out a value which is high enough and then finetune it. Try using the simpler config variant first (ie. common threshold value for all frequencies). Use the advanced variant only if the first one does not perform well.