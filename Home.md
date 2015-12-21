# Configuring `ntfy`
`ntfy` is configured with a json file stored at `~/.ntfy.json`.

## Backends
The `backend` key specifies what backend to use by default. Each backend has it's own configuration, stored in a key of it's own name. For example:
```
{
  "backend": "pushbullet",
  "pushbullet" {"access_token": "hunter2"}
}
```

The available backends are (click each to read the documentation of it's configuration keys):
 * [pushover](pushover)
 * [pushbullet](pushbullet)
 * [linux](linux)
