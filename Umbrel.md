# Umbrel

Guide for running Canary on [Umbrel](https://umbrel.com/).

## ntfy notifications

To use ntfy push notifications with your local Umbrel instance, configure the ntfy URL as:

```
http://ntfy_app_1
```

This is the internal Docker hostname that Canary uses to reach the ntfy container. You will also need to create an access token in your ntfy instance and provide it in the Canary configuration.
