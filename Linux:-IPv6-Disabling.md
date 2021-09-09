## Change the config file
Edit `/etc/sysctl.d/99-sysctl.conf` and add the following lines:

```
net.ipv6.conf.all.disable_ipv6=1

net.ipv6.conf.default.disable_ipv6=1

net.ipv6.conf.lo.disable_ipv6=1`
```

## Reload rules
`sysctl --system`

