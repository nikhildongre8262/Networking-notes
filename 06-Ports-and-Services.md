# Ports and Services

A port identifies a specific application or service
on a device.

## Common Port Numbers

| Port | Protocol / Service |
|---|---|
| 20, 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67, 68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3389 | RDP |

## Port Categories

- Well-known ports: 0–1023
- Registered ports: 1024–49151
- Dynamic/Private ports: 49152–65535

## Important Points

- TCP and UDP maintain separate port spaces.
- A port number alone does not guarantee which
  application is using it.
- A firewall can allow or block traffic by port.

> Security Tip:
> Avoid exposing unnecessary services to the Internet.
