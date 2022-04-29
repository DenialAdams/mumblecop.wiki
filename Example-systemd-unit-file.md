If you are using systemd as your init system (many modern linux distributions) the following file will work as a service file for mumblecop. Replace the user, workingdirectory and execstart variables as indicated.

```
[Unit]
Description=Mumble Admin Bot
After=murmur.service mpd.service

[Service]
Type=simple
User=YOUR_LINUX_USERNAME_HER
WorkingDirectory=YOUR_MUMBLECOP_DIRECTORY
ExecStart=YOUR_MUMBLECOP_DIRECTORY/bot.rb
RemainAfterExit=yes
Restart=always

[Install]
WantedBy=multi-user.target
```

Save as mumblecop.service, place in /etc/systemd/system/robocop.service (requires root) and then run systemctl enable mumblecop (again as root) and it will start on boot. From then on systemctl run mumblecop will run it immediately.
