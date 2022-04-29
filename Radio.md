To add radio streams, go to your config.yml and add a line in the plugins section:

```
plugins:
  radio:
    stations: {fallout: 'http://46.101.243.245:8000/falloutfm1', electro_swing: 'http://groove.wavestreamer.com:7115/live', rpg: 'http://stream.rpgamers.net:8000/rpgn'}
  urltoimg:
    max_size: 256
  volume:
    min_volume: 5
```

That is what my plugins section looks like, yours may vary :) Currently, all radio titles should be one word.

To actually GET the stream urls, you can open up the pls/m3u file (with notepad or some text editor) and take out the stream url from there.
