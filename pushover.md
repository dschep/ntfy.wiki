# Pushover Backend
## Config keys:
 * api_token
 * user_key

## Example
```
{
  "backend": "pushover",
  "pushover": {
      "user_key": "slkdafjldsajf",
      "api_token": "ahgasdgsdg"
  }
}
```

## Command options
 * Device: The device name of a device to push to, Optional.

### Example
```
ntfy -o device $DEVICE_NAME send test
```