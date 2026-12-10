# Common Network Commands

## Windows

| Command | Purpose |
|---|---|
| ipconfig | Displays IP configuration |
| ipconfig /all | Displays detailed configuration |
| ipconfig /release | Releases DHCP IPv4 address |
| ipconfig /renew | Requests a DHCP IPv4 address |
| ping | Tests network reachability |
| tracert | Traces the route to a destination |
| nslookup | Queries DNS |
| arp -a | Displays the ARP cache |
| netstat -ano | Displays network connections and PIDs |

## Linux

| Command | Purpose |
|---|---|
| ip addr | Displays IP addresses |
| ip route | Displays routing table |
| ping | Tests network reachability |
| traceroute | Traces network route |
| dig | Queries DNS |
| ss -tuln | Displays listening TCP/UDP sockets |
| ip neigh | Displays neighbor table |

## Troubleshooting Order

1. Check IP configuration.
2. Ping the local gateway.
3. Ping a public IP address.
4. Test DNS resolution.
5. Check the route and firewall.

> Example:
> If pinging 8.8.8.8 works but domain names
> do not resolve, investigate DNS configuration.

## Practical Example: Network Troubleshooting (Windows)

**Scenario:** Your computer is connected to Wi-Fi, but a website is not opening.

### Step 1: Check IP Configuration

```bash
ipconfig /all
```
Check your IP address, default gateway and DNS server.

### Step 2: Test Network Connectivity

```bash
ping <default-gateway-ip>
```
Checks connectivity to your router.

### Step 3: Test Internet Connectivity

```bash
ping 8.8.8.8
```
Checks whether the external destination is reachable.

### Step 4: Check DNS Resolution

```bash
nslookup google.com
```
Checks whether the domain name resolves to an IP address.

### Step 5: Trace Network Route

```bash
tracert google.com
```
Shows the network path toward the destination.

> **Key Learning:** These commands help identify IP configuration, connectivity, DNS and routing issues during network troubleshooting.
