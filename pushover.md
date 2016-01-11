# Pushover Backend
## Config keys:
 * api_token (Optional)
 * user_key

## Example
```
{
  "backend": "pushover",
  "pushover": {
      "user_key": "slkdafjldsajf",
  }
}
```

## Command options
 * Device: The device name of a device to push to, Optional.

### Example
```
ntfy -o device $DEVICE_NAME send test
```