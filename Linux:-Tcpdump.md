## Listen on all interfaces:
`tcpdump -i any`

## Listen on all interfaces and do not resolve host names:
`tcpdump -n -i any`

## Listen on a specific interface:
`tcpdump -i eth0`

## Capture packets from a specific host:
`tcpdump host <host_ip_address>`

## Capture packets from a specific port:
`tcpdump port 443`

## Capture packets from a specific source address:
`tcpdump src <source_host_address>`

## Capture packets from a specific destination address:
`tcpdump src <destination_host_address>`