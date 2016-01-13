# Configuring `ntfy`
`ntfy` is configured with a json file stored at `~/.ntfy.json`.

## Backends
The `backends` key specifies what backends to use by default. Each backend has it's own configuration, stored in a key of it's own name. For example:
```
{
  "backends": ["pushbullet"],
  "pushbullet" {"access_token": "hunter2"}
}
```

Note: v0.2.1 and older supported only a single backend, to support old configuration files ntfy will still accept a single backend (a string instead of a list of strings) with the key 'backend'.

The available backends are (click each to read the documentation of it's configuration keys):
 * [pushover](pushover)
 * [pushbullet](pushbullet)
 * [xmpp](xmpp)
 * [linux](linux)
