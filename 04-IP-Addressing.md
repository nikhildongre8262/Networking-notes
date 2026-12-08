# IP Addressing

An IP address is a logical address used to identify
a device on an IP network.

## IPv4

- 32-bit address
- Written in four decimal octets
- Example: 192.168.1.10

## IPv6

- 128-bit address
- Written in hexadecimal
- Example: 2001:db8::1

## Private IPv4 Address Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

## Important Terms

- Public IP: Routable on the public Internet.
- Private IP: Used inside private networks.
- Subnet Mask: Identifies the network and host portions.
- Default Gateway: Router used to reach other networks.
- Loopback: 127.0.0.1 in IPv4.

> Example:
> IP: 192.168.1.10
> Gateway: 192.168.1.1
>
> The gateway is usually the router that connects
> the local network to other networks.
