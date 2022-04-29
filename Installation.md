**Pytsh has written a complete installation guide for debian/ubuntu [here](https://www.reddit.com/r/mumblecop/comments/3ff7jx/mpd_and_other_dependencies_installation_guide/)**

# Complete Linux Installation Instructions

These instructions are assuming a complete, streaming support setup. MPD and youtube-dl are not needed for mumblecop to function, provided the audio and music_websites plugins are disabled.

* Install Ruby and Rubygems. Ruby 2.0.0 or greater is needed for all features to work properly.
* Install MPD and enable it to run on boot (varies for each distribution.) MPD should be version 0.19.8 or greater for youtube/soundcloud audio to work properly.
* Install the Opus library
* Edit /etc/mpd.conf to include a FIFO output and restart MPD. This is an example of a complete mpd.conf that would be suitable for mumblecop purposes only:

```
audio_output {
    type                    "fifo"
    name                    "my_fifo"
    path                    "/tmp/mpd.fifo"
    format                  "48000:16:1"
}
user "mpd"
pid_file "/run/mpd/mpd.pid"
db_file "/var/lib/mpd/mpd.db"
state_file "/var/lib/mpd/mpdstate"
playlist_directory "/var/lib/mpd/playlists"
music_directory "/var/lib/mpd/music"
```

* Install youtube-dl
* Install mercurial and clone the project OR download the latest zip from bitbucket.

```
git clone https://github.com/DenialAdams/mumblecop.git
```

OR

```
unzip mumblecop.zip
```

* Copy config-sample.yml to config.yml in the mumblecop folder and edit it to your liking (see config.yml) (NOTE: Audio will not work until use-mpd is set to true)
* Install the gems (run gem install bundler first if bundle is not installed.) This should be run in the mumblecop directory (where Gemfile is.)

```
bundle install
```

* Start mumblecop

```
ruby bot.rb
```

You can use a program such as tmux, GNU screen, or a systemd service file to keep it running in the background / automatically start it.
