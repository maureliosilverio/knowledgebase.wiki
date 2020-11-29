## Check if the firewall is running:
`firewall-cmd --state`

## list zones:
`firewall-cmd --list-all-zones`

## show open ports:
`firewall-cmd --list-ports`

## Allow traffic to a port/protocol:
`firewall-cmd --add-port=<port>/<protocol>`

## allow traffic to a service:
`firewall-cmd --zone=public --add-service=<service_name>`

## Reload the configuration:
`firewall-cmd –reload`