To obtain the hash of a REGISTERED user (to register a user, make sure you are on an administrator account and right click on the user and press "Register") run the mumblecop command

```
hash <username>
```

This will output their unique hash. This is bound to their certificate, and will persist even if they change username, etc. If you edit trusted-users.yml to include this value, every plugin marked as trusted only can now be run by them and any other trusted user. To mark a plugin as trusted you can change it like so in config.yml (if there is already a plugins: section, merge them.)

```
plugins:
  volume:
    condition: :trusted
```

This means that volume can now only be run by trusted users.
