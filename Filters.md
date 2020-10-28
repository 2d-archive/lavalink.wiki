This lavalink repo implements [lavadsp](https://github.com/natanbc/lavadsp) filters.

*P.S.* some of the lavadsp filter descriptions are taken from the repo itself.

This is the payload you would use.

```json
{
  "op": "filters",
  "guildId": "...",
  ...
}
```

## (lavadsp) Timescale

> [Time stretch and pitch scale](https://en.wikipedia.org/wiki/Audio_time_stretching_and_pitch_scaling) filter implementation.  

`pitch`, `speed`, and `rate` are Floats. Each property has a default of `1.0`

```json
{
  ...
  "timescale": {
    "pitch": 1.1, // The audio pitch.
    "rate": 1.2, // The playback rate.
    "speed": 1.0 // The playback speed
  }
}
```

## Equalizer

> The equalizer filter works the same as the equalizer **op** within lavalink.

```json
{
  ...
  "equalizer": {
    "bands": [ 
      { 
        "band": 3, 
        "gain": .3 
      }, 
      { 
        "band": 4, 
        "gain": .3 
      } 
    ]
  }
}
```

## (lavadsp) Volume

> Updates the effect volume, with a multiplier ranging from 0 to 5.

```json
{
  ...
  "volume": 1.5
}

## Tremolo

> [Tremolo](https://en.wikipedia.org/wiki/Tremolo) filter implementation.

```json
{
  "tremolo": {
    "depth": .5, // The effect depth.
    "frequency": 2 // The effect frequency.
  }
}
```

More Filter Documentation Coming...
