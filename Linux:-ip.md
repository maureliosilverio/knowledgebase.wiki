## show ip list
`ip a`

## show link information
`ip link show dev <interface>`

## Bring up an interface
`ip link set dev <interface> up`

## show route table
`ip r`

## add new ip on interface
`ip addr add <ip address>/<mask> dev <device>`

## remove ip from interface
`ip addr del <ip address>/<mask> dev <device>`

## show neighbours (similar to arp)
`ip neigh`

## Set MTU for an interface
`ip link set <interface_name> mtu 9000`
