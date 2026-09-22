RTLSDR-Airband can record MP3-compressed audio to local files for archiving
purposes.

## Syntax

`outputs` is a list of outputs where the audio stream of a particular channel
is to be routed. An output is a group of settings enclosed in braces `{ }`. The
number of outputs per channel is unlimited.

```text
outputs: (
  {
    type = "file";
    directory = "/home/pi";
    filename_template = "TOWER";
#   continuous = false;
#   split_on_transmission = false;
#   include_freq = false;
#   append = true;
#   dated_subdirectories = true;
#   split_min_file_time = 1.0;
#   split_max_file_time = 3600;
#   split_max_idle_time = 0.5;
  }
);
```

Want more outputs? Just repeat the braced section several times and separate
individual sections with a comma, like this:

```text
outputs: (
  {
    # ... settings for output 1
  },
  {
    # ... settings for output 2
  }
# , ... more outputs here
);
```

Remember, do not put a comma after the closing brace of the last output. This
is a syntax error.

## Explanation of keywords

* `type` (string, required) - type of this output. Put "file" here.
* `directory` (string, required) - the directory path where audio files will be
  stored. It must be created beforehand.
* `filename_template` (string, required) - the file name prefix. RTLSDR-Airband
  appends the current date and UTC time to it and creates a new file on top of
  every hour. A .mp3 suffix is added automatically.
* `continuous` (boolean, optional) - whether RTLSDR-Airband shall record the
  audio continuously (true) or skip silence periods when squelch is closed
  (false). The default is false.
* `split_on_transmission` (boolean, optional) - if enabled, it caused a new
  file to be created for every transmission heard on the channel. The default
  is false. If enabled, then `continuous` option must be disabled.
* `include_freq` (boolean, optional) - if enabled, it causes the current
  channel frequency to be appended to the filename. This is especially useful
  when operating in scan mode with `split_on_transmission` feature enabled, as
  it makes it easy to find out the frequency of each saved transmission. The
  default is false.
* `append` (boolean, optional) - if set to true (the default), RTLSDR-Airband
  will append the recording to the file, if it already exists. When false, the
  old file will be overwritten.
* `dated_subdirectories` (boolean, optional) - if set to true (default is false),
  output files will be placed in dated subdirectories with the format 
  `<directory>/YYYY/MM/DD`
* `split_min_file_time` (number, optional) - with `split_on_transmission`
  enabled, the minimum time in seconds a file stays open before it can be
  closed on idle. Must be at least 1.0, since file names carry a timestamp with
  1-second resolution. Overrides the global setting of the same name. The
  default is 1.0. See [Tuning split_on_transmission](#tuning-split_on_transmission).
* `split_max_file_time` (number, optional) - with `split_on_transmission`
  enabled, the maximum time in seconds a file stays open. A file is closed when
  it reaches this length, even if the transmission is still going. Must be
  greater than `split_min_file_time`. Overrides the global setting of the same
  name. The default is 3600 (one hour).
* `split_max_idle_time` (number, optional) - with `split_on_transmission`
  enabled, how long in seconds no audio may be written before the file is
  closed and the next transmission goes into a new file. Must be greater
  than 0. Overrides the global setting of the same name. The default is 0.5.

## Marking of recording interruptions

When `append` option is set to true and RTLSDR-Airband is about to continue
writing to an existing file, a series of short beeps will be appended to the
file first to indicate the place where discontinuity of the recording has
occurred. When `continuous` option is also set to true, RTLSDR-Airband will
append a period of silence of appropriate length to preserve the time scale
continuity in the file.

## Tuning split_on_transmission

When `split_on_transmission` is enabled, three settings control when the
current file is closed. The next transmission then starts a new file. A file
is closed when either of these is true:

* it has been open longer than `split_max_file_time`, or
* it has been open longer than `split_min_file_time` **and** the channel has
  been idle (no transmission) for longer than `split_max_idle_time`.

All three values are in seconds and may be integers or decimals. Each can be
set:

* on an individual `file` or `rawfile` output, which affects only that output,
* at the top level of the config, which sets the default for all outputs (see
  [[Global settings|Configuring Global settings]]),
* or not at all, in which case the built-in defaults apply.

A per-output value takes precedence over the global value, which takes
precedence over the default:

| Setting | Default | Constraint |
|---------|---------|------------|
| `split_min_file_time` | 1.0 | at least 1.0 |
| `split_max_file_time` | 3600 | greater than `split_min_file_time` |
| `split_max_idle_time` | 0.5 | greater than 0 |

Notes:

* These settings only take effect together with `split_on_transmission = true`.
  If they are set on an output without it, RTLSDR-Airband logs a warning and
  ignores them. The values are still checked, so typos are caught.
* They are not allowed on outputs of mixers, which do not support
  `split_on_transmission`. Setting them there is a configuration error.

## Local timestamps in file names

RTLSDR-Airband puts UTC timestamps in the names of recorded files by default.
This can be changed to local time, if desired:

```text
localtime = true;
```

This is a global option, so put it at the top level of your config (ie. outside
of the `devices` section.

Now you may want to read about configuring other output types for your
channels:

* [[Icecast|Configuring Icecast outputs]]
* [[PulseAudio|Configuring PulseAudio outputs]]
* [[UDP audio stream|Configuring UDP outputs]]
* [[Raw I/Q file|Configuring rawfile outputs]]

or jump straight to:

* [[Running]]
