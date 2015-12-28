# Dependencies

(TBD)

# Service file

see `mininas.service` in `overlay/lib/systemd/system` folder

**NOTE:** `&` must be used to put jobs to background, otherwise the console will be hold to service if launching service in terminal.

# Service Control and Log

in `ssh` terminal:

## Check Status
```
systemctl status mininas
systemctl start mininas
systemctl stop mininas
```

## Check Log

```
journalctl -u mininas
```

follow
```
journalctl -u mininas -f
```