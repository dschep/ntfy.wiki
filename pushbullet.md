# Pushbullet Backend
## Config keys:
 * access_token
## Example
```
{
  "backends": ["pushbullet"],
  "pushbullet": {
      "access_token": "ahgasdgsdg"
  }
}
```

## Command options
 * device_iden: The device iden of a device to push to, Optional.

### Example
```
ntfy -o device_iden $DEVICE_IDEN send test
```