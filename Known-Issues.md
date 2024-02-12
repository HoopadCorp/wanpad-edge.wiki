You may encounter the following known issues.

# Scripts
## POSIX

We should rewrite all scripts using pure POSIX shell.

## `/wanpad-edge/maintenance/startup_cmd.sh`

It should set the hostname before regenerating new host keys for SSH."

## Disable hostname lookup in sudo

We should create a file under `/usr/local/etc/sudoers.d` directory with content below:

```sudo
Defaults !fqdn
```