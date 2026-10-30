RTLSDR-Airband can optionally produce channel utilization statistics. The
following metrics are currently supported:

* activity counter (for each frequency) - indicate the amount of time the
  frequency has been busy. This is measured as the number of loops in the
  output thread during which the frequency was active.
* noise floor (for each frequency) - as displayed in the textual waterfalls.
* dropped short transmissions (for each frequency,
  `channel_split_tx_dropped_counter`) - the number of transmissions / split
  files deleted for being shorter than `split_tx_drop_shorter_than`. Always
  present, and 0 when that option is not used. See
  [Dropping short transmissions](Splitting-recordings-by-transmission#dropping-short-transmissions).
* sample buffer overflow counter (for each device) - incremented every time the
  sample buffer of a particular was not drained quickly enough. Non-zero values
  may indicate insufficient CPU power.

Use `stats_filepath` global option to enable this feature:

```text
stats_filepath = "/var/tmp/rtl_airband_stats.txt";
```

The file is written at startup, rewritten every 15 seconds, and written once
more on shutdown. To change the interval, set
[`stats_update_interval`](Configuring-Global-settings):

```text
stats_update_interval = 5;
```

The format is meant to be ingested by Prometheus and is described
[here](https://github.com/prometheus/docs/blob/main/docs/instrumenting/exposition_formats.md).
