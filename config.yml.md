In depth explanation of every element in config.yml

```
username: Mumblecop
```

The username that mumblecop will use when connecting to the server. This should not contain spaces or special characters.

```
password:
```

The password that mumblecop will use when connecting to the server. Can be left blank.

```
address: localhost
```

The address of the mumble server mumblecop will connect to.

```
port: 64738
```

The port of the mumble server mumblecop will connect to.

```
triggers: ['mumblecop', 'mc']
```

Mumblecop will listen to these triggers in it's channel preceding a command.

Example: mumblecop help

Just typing help will do nothing, unless it is sent as a private message to mumblecop. The trigger is needed.

```
comment: :text
```

The type of comment mumblecop will set for itself in mumble. :text, the default, uses the comment_text field.

```
comment_text: "I am mumblecop"
```

The text comment mumblecop will set for itself in mumble when using the comment setting :text. Other comment plugins may read this setting. Can be blank.

```
use-mpd: false
```

Needs to be set to true for mumblecop to stream audio. If set to true, you are indicating you have a properly configured MPD installation that is up and running. (See Installation)

```
initial-volume: 5
```

The default volume for mumblecop. Meaningless if use-mpd is false.

```
mpd-port: 6600
```

Port Mumblecop will connect to MPD on. Meaningless if use-mpd is false.

```
mpd-address: localhost
```

The address that Mumblecop will connect to MPD at. Meaningless if use-mpd is false.

```
plugin-update-rate: 0.1
```

The rate that Mumblecop will query plugins for any commands. A value of 1 means it will make a query every second. The default is to query 10 times a second.

```
default-plugin-condition: :all
```

This can be set to :trusted, which means only Trusted Users can run Mumblecop commands. This can also be set on a plugin by plugin basis (see the last part of this document)

```
verbose-chat-log: true
```

If true, causes Mumblecop to output the user hashes along with their username in the log.

```
multithread-commands: true
```

By default, Mumblecop launches a new thread for each command as to not to cause any hangs if two commands are executed at the same time. This can be set to false here, but be advised it could break plugins or cause frustrating behavior.

```
mpd-callbacks: true
```

This allows mpd callbacks which some plugins may use (such as the now playing in comment plugin.) This can be disabled for a slight performance boost, at the cost of those plugins not working.

```
bitrate: 96000
```

The default bitrate of mumblecop is quite low. You can set it higher using the bitrate field in the config here, to obtain a higher quality. A setting of 96000 here is about 128kbps. The default is about half of this (mumble-ruby default.) When editing this you should keep in mind the bitrate setting in your mpd.conf. Also, I have had mixed results reported when altering the bitrate so keep that in mind if any issues arise.

```
debug: false
```

Global config setting that plugins can use to determine whether or not to output debug information.

```
plugins:
  volume:
    min_volume: 5
```

The rest of config.yml is devoted to editing plugins. In this instance, the 'min_volume' attribute of the plugin 'volume' is set to 5. Any plugin can be modified this way. The name of the plugin is the name of the class, in all lowercase. Plugin authors may choose to include a list of settings that users can change with their plugin, so if you are looking to change a setting, you should begin there. Other settings that can always be changed include condition, which can be set to :trusted to only allow trusted users to run it.
