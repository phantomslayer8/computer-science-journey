# Networking Fundamentals

> Understand how Linux identifies devices, communicates across networks, and uses common tools to inspect connectivity and retrieve information.

<p align="center">
  <strong>Understand addresses · Explore connections · Practise network commands</strong>
</p>

---

## Contents

- [1. What is a network?](#1-what-is-a-network)
- [2. IP addresses](#2-ip-addresses)
- [3. Ports](#3-ports)
- [4. DNS basics](#4-dns-basics)
- [5. Network interfaces](#5-network-interfaces)
- [6. The ip command](#6-the-ip-command)
- [7. ping — Test reachability](#7-ping--test-reachability)
- [8. ss — Inspect sockets](#8-ss--inspect-sockets)
- [9. curl — Transfer data with URLs](#9-curl--transfer-data-with-urls)
- [10. wget — Retrieve files](#10-wget--retrieve-files)
- [11. Useful commands and safe practices](#11-useful-commands-and-safe-practices)

## 1. What is a network?

A **computer network** is a group of connected devices that can exchange data. Devices communicate using agreed rules called **protocols**.

Examples include:
- A home network connecting laptops, phones, and a router.
- A school or office network connecting computers and servers.
- The internet, which connects networks around the world.

Linux provides command-line tools to inspect network configuration, test basic reachability, view connections, and communicate with network services.

## 2. IP addresses

An **IP address** is a numerical address used to identify an interface on an IP network. It helps data reach the correct destination.

There are two main versions:

| Version | Example | Description |
|---|---|---|
| IPv4 | `192.168.1.10` | 32-bit address, written as four decimal numbers separated by dots. |
| IPv6 | `2001:db8::10` | 128-bit address, written in hexadecimal groups separated by colons. |

### Public and private IPv4 addresses

A **public IP address** is used for addressing on the public internet.

A **private IP address** is used inside private networks and is not directly routed across the public internet. Common private IPv4 ranges are:

| Range | Address range |
|---|---|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` |

A home router commonly assigns private addresses to devices on the local network.

### Loopback address

The loopback address refers to the local device itself.

- IPv4 loopback: `127.0.0.1`
- IPv6 loopback: `::1`

The hostname `localhost` commonly resolves to a loopback address.

### IP address and subnet prefix

An IP address is commonly shown with a **prefix length**, such as `192.168.1.10/24`. The prefix indicates how many leading bits identify the network portion of the address.

For example, `/24` in IPv4 is equivalent to the subnet mask `255.255.255.0`.

## 3. Ports

An IP address helps identify a network interface. A **port** helps identify the particular application or service communicating through that interface.

Ports are used by transport protocols such as TCP and UDP. Port numbers range from 0 to 65535.

Examples of commonly used ports:

| Port | Common use |
|---:|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 25 | SMTP |

These are conventional assignments; a service can be configured to use a different port.

### TCP and UDP

- **TCP (Transmission Control Protocol):** establishes a connection and provides reliable, ordered delivery of a byte stream.
- **UDP (User Datagram Protocol):** sends independent datagrams without TCP's connection and delivery guarantees.

A network endpoint is often described using an IP address, transport protocol, and port number.

**Remember:** An IP address identifies the network interface; a port identifies an application endpoint on that device.

## 4. DNS basics

**DNS (Domain Name System)** translates human-readable domain names into information used by network applications, commonly IP addresses.

For example, instead of remembering a server's IP address, you can use a name such as `example.com`.

A simplified lookup process:

1. An application needs to connect to a domain name.
2. The system checks available local or cached DNS information.
3. If needed, it asks a configured DNS resolver.
4. The resolver returns the requested record when it can find one.
5. The application can use the returned address to connect to the server.

Common DNS record types:

| Record | Purpose |
|---|---|
| `A` | Maps a name to an IPv4 address. |
| `AAAA` | Maps a name to an IPv6 address. |
| `CNAME` | Provides an alias from one name to another. |
| `MX` | Identifies mail servers for a domain. |
| `NS` | Identifies authoritative name servers for a domain. |
| `TXT` | Stores text associated with a domain, often used for verification and email policies. |

DNS is not the same as a web browser or the website itself. It is a naming system used by many network services.

## 5. Network interfaces

A **network interface** is a connection point through which a device sends and receives network traffic.

Examples include:

- Ethernet interface: a wired network connection.
- Wi-Fi interface: a wireless network connection.
- Loopback interface: communication with the local device.
- Virtual interface: an interface created by virtual machines, containers, VPNs, or other software.

Linux interface names vary. You might see names such as `eth0`, `ens33`, or `wlan0`.

An interface can have:
- A name.
- A state, such as up or down.
- One or more IP addresses.
- Link information, such as Ethernet or wireless details.

## 6. The `ip` command

The `ip` command from the iproute2 suite is used to inspect and manage network interfaces, addresses, and routes.

### Show network interfaces and addresses

```
ip addr
```

A shorter form:

```
ip a
```

### Show only network links

```
ip link
```

This displays interfaces and their link-layer state.

### Show the routing table

```
ip route
```

The routing table helps the system decide where to send network packets. A line beginning with `default` usually describes the default route used when no more specific route matches.

### Show IPv4 addresses

```
ip -4 addr
```

### Show IPv6 addresses

```
ip -6 addr
```

### Bring an interface up or down

The following commands change interface state and may interrupt connectivity. Use them only on a system and interface you are authorised to administer:

```
sudo ip link set dev <interface> up
sudo ip link set dev <interface> down
```

Replace `<interface>` with the actual interface name. Do not take down the interface you rely on for remote access.

## 7. `ping` — Test reachability

The `ping` command sends ICMP Echo Request messages and listens for Echo Replies. It is commonly used for a basic connectivity check.

Example:

```
ping -c 4 1.1.1.1
```

The `-c 4` option sends four requests and then stops.

You can also test a domain name:

```
ping -c 4 example.com
```

This can help check both name resolution and basic reachability.

### Understanding the output

Depending on the response, `ping` may show:
- Whether replies were received.
- Round-trip time, usually shown in milliseconds.
- Packet loss.
- Minimum, average, and maximum response times.

**Important:** A failed ping does not always mean a host is offline. Firewalls or network settings may block ICMP messages while other services remain reachable. A successful ping also does not prove that a particular application or port is working.

## 8. `ss` — Inspect sockets

The `ss` command displays socket information. It is useful for inspecting network connections and listening services.

Show listening TCP and UDP sockets:

```
ss -tul
```

Common options:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets. |
| `-u` | UDP sockets. |
| `-l` | Listening sockets. |
| `-n` | Show numerical addresses and port numbers. |
| `-p` | Show process information when permitted. |
| `-a` | Show listening and non-listening sockets. |

Examples:

Show listening TCP sockets:

```
ss -tln
```

Show all TCP sockets:

```
ss -tan
```

Show process information where permissions allow:

```
sudo ss -tulpn
```

A **listening socket** is waiting for incoming communication. An **established TCP socket** represents an active TCP connection.

Do not assume that every listening port is a security problem. Identify the service and understand why it is listening.

## 9. `curl` — Transfer data with URLs

`curl` transfers data to or from a server using a URL. It supports several protocols, including HTTP and HTTPS.

Display the response from a web page:

```
curl https://example.com
```

Show response headers:

```
curl -I https://example.com
```

Display only the HTTP response status code:

```
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

Follow HTTP redirects:

```
curl -L https://example.com
```

Save the response to a file:

```
curl -o page.html https://example.com
```

### Understanding a basic HTTP response

When using HTTP or HTTPS, a server returns a response that includes a status code and may include headers and a response body.

Some common status codes:

| Code | Meaning |
|---:|---|
| 200 | OK — request succeeded. |
| 301 | Moved Permanently — resource has a new permanent location. |
| 302 | Found — temporary redirect. |
| 403 | Forbidden — server refuses the request. |
| 404 | Not Found — requested resource was not found. |
| 500 | Internal Server Error — server encountered an error. |

A status code is only one part of a response; headers and the response body may provide more context.

## 10. `wget` — Retrieve files

`wget` is a command-line utility for retrieving files from web servers. It commonly supports HTTP, HTTPS, and FTP.

Download a file:

```
wget https://example.com/file.txt
```

Choose the output filename:

```
wget -O notes.txt https://example.com/file.txt
```

Continue a supported interrupted download:

```
wget -c https://example.com/file.zip
```

Save the downloaded file in a chosen directory:

```
wget -P ~/Downloads https://example.com/file.txt
```

### `curl` and `wget`

| `curl` | `wget` |
|---|---|
| Useful for making requests and inspecting server responses. | Commonly used for downloading files. |
| Prints response data to standard output by default. | Saves retrieved content to a file by default. |
| Supports many protocols and detailed request options. | Supports download-oriented features such as continuing downloads. |

Both tools can do more than these basic examples. Choose the one that best fits the task.

## 11. Useful commands and safe practices

| Command | Purpose |
|---|---|
| `ip addr` | Shows interfaces and IP addresses. |
| `ip link` | Shows network interfaces and link state. |
| `ip route` | Shows the routing table. |
| `ping -c 4 example.com` | Sends four ICMP echo requests. |
| `ss -tul` | Shows listening TCP and UDP sockets. |
| `ss -tan` | Shows all TCP sockets numerically. |
| `curl -I URL` | Requests response headers. |
| `curl -L URL` | Follows redirects. |
| `wget URL` | Downloads a resource. |

### Common mistakes

- **Confusing IP addresses and ports:** they identify different parts of a network endpoint.
- **Assuming ping tests a website:** it tests ICMP reachability, not whether the website's application is healthy.
- **Assuming DNS is the internet connection:** DNS resolves names; it does not carry all application data.
- **Assuming every listening port is dangerous:** identify the service and its purpose before drawing conclusions.
- **Treating a command's failure as a complete diagnosis:** routing, DNS, firewalls, server availability, and local configuration can all affect results.
- **Changing interface settings without checking:** you can disconnect your own system or remote session.

### Safe practices

- Practise on your own device, local lab, or systems where you have permission.
- Use familiar public example domains for basic command practice.
- Do not scan or probe networks you do not own or have permission to test.
- Be careful when changing interface addresses, routes, or link state.
- Review downloaded files and use trusted sources.

### Remember

IP addresses identify network interfaces, ports identify application endpoints, and DNS helps translate domain names into addresses. Use `ip` to inspect configuration, `ping` for basic ICMP reachability, `ss` to view sockets, and `curl` or `wget` to retrieve network resources.

---

<p align="center">
  <strong>Understand the address. Follow the connection. Learn how systems communicate.</strong>
</p>
