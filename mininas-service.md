# Dependencies

(TBD)

# Service file

(TBD)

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