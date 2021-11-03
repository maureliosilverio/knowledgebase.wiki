## show ip list
`ip addr`

## show only ip version 4:
`ip -4 addr`

## show colorful output:
`ip -c -4 addr`

## show link information
`ip link show dev <interface>`

## Bring up an interface
`ip link set dev <interface> up`

## show route table
`ip route`

## add new ip on interface
`ip addr add <ip address>/<mask> dev <device>`

## remove ip from interface
`ip addr del <ip address>/<mask> dev <device>`

## show neighbours (similar to arp)
`ip neigh`
