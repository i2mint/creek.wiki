# Example interfaces

## MultiStream matrix

```python
s = MultiChannelStream(...)
channels = list(s)  # list of channels
ch = channels[0]
s[ch]  # time-sliceable iterable
s[ch][bt:tt]  # the data that happened between (timestamps) `bt` and `tt` (by default `bt` inclusive and `tt` exclusive.
```

`s[ch][bt:tt]` is a default choice here, but different contexts could call for different variation of this interface. 
For example:
* `s[ch, bt:tt]` (e.g. see [`AudioSegment`](https://github.com/otosense/hear/blob/master/hear/tools.py) which does this where `ch` is a filename, or any key that leads to a sliceable waveform -- note that `AudioSegment` also caches the waveform in memory so that multiple slices of a same `ch` (key) are optimized.
* `s[bt:tt][ch]`: If we (mostly) need all the channel data for a give slice

In some cases, it's easy (and not dangerous) to support multiple such interfaces. For example: `s` could support both `s[ch][bt:tt]` and `s[ch, bt:tt]`. Note that `s[ch][bt:tt]` and `s[ch, bt:tt]` could be equivalent, or even the code for one just using the code for the other; but in some cases `s[ch, bt:tt]` could offer opportunities for optimization since the code now has more visibility on the user's intentions (get data for channel, and slice it... This may remind you of the optimization opportunities of GraphML over REST.). 

Note that the concerns expressed above are separate, but will need to play along with a few other related concerns: Index unit, sourcing, and caching.


### Index unit

What is the unit of the indexing (enumeration, utc time, size based etc.)? See [`creek.tools.DynamicIndexer`](https://github.com/i2mint/creek/blob/master/creek/tools.py) for some ideas/code about that. 

It's important that when objects are timestamped, that interval queries responses be as time aligned as possible. 
For example, this means that enumeration indices will only do if there's only one channel, or all channels have the same item (time) size, step and rate.

### Sourcing

How does is the source data actually generated?

In the case of persisted data, we usually want to have the data be _pulled_ from the source as it's needed from the consuming process. 
Usually you also want to batch and preprocess requests (e.g. sort) and use caching to optimize IO.

Further, when persisted data is multi-dimensional (multi-channel) and/or is sourced from various places, 
one needs to decide how the iteration is actually being seeded.
For example, if we have annotated audio, it is sometimes better to iterate through the annotations and retrieve the audio according to 
the references therein, but sometimes better to iterate through the audio source and pull in the relevant annotation accordingly.

In the case of live data, the iteration is (ultimately) being seeded by time itself. 
And time doesn't wait. 
This means that a buffer is required to make live data available enough time for it to be sliced. 

### Caching

A buffer is just one instance of using a cache in the live data case. 
Other kinds of cache are also useful in persisted data cases to optimize IO etc.

### See also
* [Slicing indexed segment streams](https://github.com/i2mint/creek/issues/2)
* [stream2py issues](https://github.com/i2mint/stream2py/issues)



**Below are a few older notes kept around for further information (but take with a grain of salt).**

# Resources

Bits that may be useful:

`InfiniteSeq`
- https://github.com/i2mint/creek/blob/master/creek/infinite_sequence.py
- https://github.com/i2mint/creek/blob/master/creek/scrap/multi_streams.py

`AudioSegment`
- https://github.com/otosense/hear/blob/master/hear/tools.py
- https://github.com/otosense/hear/blob/master/hear/session_block_stores.py (but old and too particular; read with a grain of salt, and extract ideas/code)


# Slicers

## Sample-unit timestamped data

**Problem A**: Given a `stream` of `(dbt, d)` items ordered by `dbt`, `s = Sliceable(stream)` is such that `s[qbt:qtt]` gives us the items that intersect with `(qbt, qtt)` interval. Intersection is a configurable concept. 

**Problem B**: Like problem A, but we have `((dbt, dtt), d)` items. Intersection is a bit more clear here, but still configurable. 

Problem A solves itself by computing `((dbt, dtt), d)` from `(dbt, d)`, and solving Problem B. 

Utils:
- `interval_intersection(interval_1, interval_2)`
- `slicer(data, data_interval=(dbt, dtt), query_interval=(qbt,qtt))` (just `data[intersection(...) - dbt)]`


# Audio Sources

## Files

- one file per channel
- several gluable files per channel
- several non-glueable files per channel


## Streams

- stream2py: several gluable timestamped segments


# Testing

## Data gen

- `wf_store := {ch0: Iterable[wf1, wf2, wf3], ...}` where the wfs are gapless
- `wf_store := {ch0: ch0_wf_store, ...}` where `ch0_wf_store := {bt0: wf0, ...}`


## Testing

```python
s = MultiChannelStream(...)
channels = list(s)  # list of channels
ch = channels[0]
s[ch]  # time-sliceable iterable
s[ch][bt:tt]  # the data that happened between (timestamps) `bt` and `tt` (by default `bt` inclusive and `tt` exclusive.
```

Then: 

```python
s[bt, tt]
```

Future: 
```python
s[bt, tt, :]
s[bt, tt, list_of_channels]
```





