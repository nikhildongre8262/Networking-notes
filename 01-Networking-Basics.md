# Networking Basics

## What is a Computer Network?

A computer network is a group of connected devices
that communicate and share data with each other.

## Types of Networks

| Network | Description |
|---|---|
| PAN | Personal Area Network |
| LAN | Local Area Network |
| WLAN | Wireless Local Area Network |
| MAN | Metropolitan Area Network |
| WAN | Wide Area Network |

## Important Terms

- Node: Any device connected to a network.
- Host: A device that communicates over a network.
- Packet: A unit of data transmitted over a network.
- Bandwidth: Maximum data transfer capacity.
- Latency: Time taken for data to travel.
- Throughput: Actual rate of successful data transfer.

> Remember:
> Bandwidth is capacity, while throughput is actual
> data transferred per second.

## Practical Example: Home Network

A laptop and smartphone connect to the same Wi-Fi router and share an Internet connection.

### How It Works
1. The router assigns an IP address to each device.
2. Devices communicate with each other over the local network.
3. The router forwards Internet requests to external networks.

### Practical Commands (Windows)

Check your network configuration:

```bash
ipconfig
```

Test connectivity to your router:

```bash
ping <default-gateway-ip>
```

Test Internet connectivity:

```bash
ping 8.8.8.8
```

> Key Learning: A router connects devices within a local network and provides access to other networks.
