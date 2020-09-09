## Change the config file
Edit `/etc/sysctl.d/99-sysctl.conf` and add the following line:
`net.ipv4.ip_forward = 1`

## Reload rules
`sysctl --system`