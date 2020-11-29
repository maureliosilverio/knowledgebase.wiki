## List routes
`route -n`

## Add static route:
`route add  <ip address>/<mask> gw <gateway ip> dev <device>`

## Add static route with merics:
`route add  <ip address>/<mask> gw <gateway ip> dev <device> metric <metric_number>` 

## Remove a route
`route del <ipaddress> # < delete a single ip route`

`route del -net <netaddress/mask> # < delete a network route`

`route del default gw 0.0.0.0 dev <device> # < delete a default gateway`

## Add a default gateway:
`route add default gw <ip address>`

## Permanent static routes
Create or edit `/etc/sysconfig/network-scripts/route-<interface-name>`

### Add this content:
`<target-address> via <gateway-address> dev <interface>`

### Restart network service:
`systemctl restart network`

