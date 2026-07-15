# Cisco Packet Tracer Static Routing Lab

This Cisco Packet Tracer lab demonstrates how to configure static routes between two Cisco routers to enable communication between separate LANs.

The network contains two LANs connected through a router-to-router link. Before static routes were configured, each router only knew about its directly connected networks. After the required routes were added, both routers gained a path to the remote LAN and PC1 and PC2 were able to communicate successfully.

## Lab Objectives

- Build a routed network containing two routers, two switches, and two computers.
- Configure IPv4 addressing on routers and end devices.
- Verify directly connected networks.
- Identify why remote LAN communication initially fails.
- Configure static routes on both routers.
- Verify static routes in the routing tables.
- Test communication between devices on separate LANs.
- Practice structured network troubleshooting.

## Network Topology

The network contains:

- Two Cisco 2901 routers named **NY** and **LA**
- Two Cisco 2960 Layer 2 switches
- Two computers named **PC1** and **PC2**
- Two separate LANs
- One router-to-router connection

<p align="center">
  <img width="654" height="430" alt="Image" src="https://github.com/user-attachments/assets/fb8ae456-1ab0-4c04-bfb1-f7d8930daf50" />
</p>

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| NY Router | GigabitEthernet0/1 | 192.168.10.1 | 255.255.255.0 | N/A |
| NY Router | GigabitEthernet0/0 | 192.168.20.1 | 255.255.255.0 | N/A |
| LA Router | GigabitEthernet0/0 | 192.168.20.2 | 255.255.255.0 | N/A |
| LA Router | GigabitEthernet0/1 | 192.168.30.1 | 255.255.255.0 | N/A |
| PC1 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

## Why Static Routes Are Required

Routers initially know only the networks that are directly connected to their interfaces.

Before static routing was configured:

- The NY router knew the `192.168.10.0/24` and `192.168.20.0/24` networks.
- The LA router knew the `192.168.20.0/24` and `192.168.30.0/24` networks.
- PC1 could communicate with the NY router.
- PC2 could communicate with the LA router.
- PC1 and PC2 could not communicate across the two LANs.
- Neither router had a route to the remote LAN.

Static routes were required to provide each router with a path to the network located behind the other router.

## Initial Routing Tables

The following command was used to inspect the routing tables before adding static routes:

```console
show ip route
```

Only connected and local routes appeared in the initial routing tables.

<table>
  <tr>
    <td align="center">
      <img width="649" height="660" alt="Image" src="https://github.com/user-attachments/assets/f3dc867f-60c7-405f-91d8-06b8cef216a7" />
    </td>
    <td align="center">
      <img width="639" height="656" alt="Image" src="https://github.com/user-attachments/assets/f545a7af-5018-4c3e-9d32-820ebe3b9466" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>NY Router Before Static Routing</strong></td>
    <td align="center"><strong>LA Router Before Static Routing</strong></td>
  </tr>
</table>

## Static Route Configuration

Static routes were configured using the following command format:

```console
ip route destination-network subnet-mask next-hop-address
```

Each router was given a route to the LAN located behind the other router.

### NY Router Configuration

The NY router required a route to the LA LAN at `192.168.30.0/24`.

```console
enable
configure terminal

ip route 192.168.30.0 255.255.255.0 192.168.20.2

end
```

This route sends traffic destined for the `192.168.30.0/24` network to the LA router at `192.168.20.2`.

### LA Router Configuration

The LA router required a route to the NY LAN at `192.168.10.0/24`.

```console
enable
configure terminal

ip route 192.168.10.0 255.255.255.0 192.168.20.1

end
```

This route sends traffic destined for the `192.168.10.0/24` network to the NY router at `192.168.20.1`.

## Routing Table Verification

The routing tables were checked again after the static routes were configured:

```console
show ip route
```

Static routes are identified by the letter `S` in a Cisco routing table.

<!-- Paste the two GitHub image lines inside the table below -->

<table>
  <tr>
    <td align="center">
      <img width="670" height="595" alt="Image" src="https://github.com/user-attachments/assets/885f1d8e-b4e4-4499-ad25-91ce2371bbf5" />
    </td>
    <td align="center">
      <img width="671" height="594" alt="Image" src="https://github.com/user-attachments/assets/12c84d02-57fb-4b70-a21f-150ae10ae6f7" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>NY Router Static Route</strong></td>
    <td align="center"><strong>LA Router Static Route</strong></td>
  </tr>
</table>

### New York Router Routing Table

| Route Type | Destination Network | Next Hop | Exit Interface |
|---|---|---|---|
| Connected | 192.168.10.0/24 | Directly connected | GigabitEthernet0/1 |
| Connected | 192.168.20.0/24 | Directly connected | GigabitEthernet0/0 |
| Static | 192.168.30.0/24 | 192.168.20.2 | GigabitEthernet0/0 |

The static route appeared as:

```console
S 192.168.30.0/24 [1/0] via 192.168.20.2
```

### Los Angeles Router Routing Table

| Route Type | Destination Network | Next Hop | Exit Interface |
|---|---|---|---|
| Connected | 192.168.20.0/24 | Directly connected | GigabitEthernet0/0 |
| Connected | 192.168.30.0/24 | Directly connected | GigabitEthernet0/1 |
| Static | 192.168.10.0/24 | 192.168.20.1 | GigabitEthernet0/0 |

The static route appeared as:

```console
S 192.168.10.0/24 [1/0] via 192.168.20.1
```

In `[1/0]`, `1` is the default administrative distance for a static route and `0` is the routing metric.

## Connectivity Testing

Connectivity was tested after the static routes were added.

### PC1 Testing

PC1 tested the router-to-router connection:

```console
ping 192.168.20.2
```

PC1 then tested the remote LA router interface:

```console
ping 192.168.30.1
```

Finally, PC1 tested communication with PC2:

```console
ping 192.168.30.10
```

The remote router interface and PC2 successfully returned replies. Some first attempts showed one timeout before later replies were received.

### PC2 Testing

PC2 tested communication with PC1:

```console
ping 192.168.10.10
```

PC2 received four successful replies with zero packet loss, confirming communication in the reverse direction.


<table>
  <tr>
    <td align="center">
      <img width="645" height="660" alt="Image" src="https://github.com/user-attachments/assets/78e34bf5-bf52-47de-b315-6da0c6918061" />
    </td>
    <td align="center">
      <img width="644" height="664" alt="Image" src="https://github.com/user-attachments/assets/3dda9f16-436b-42c2-86e7-6b9580a89647" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>PC1 to LA Network Testing</strong></td>
    <td align="center"><strong>PC2 to PC1 Testing</strong></td>
  </tr>
</table>

The successful tests confirmed that:

- PC1 could reach the LA router.
- PC1 could reach PC2.
- PC2 could reach PC1.
- Both routers had valid routes to the remote LANs.
- Traffic could travel through the router-to-router connection.
- Bidirectional communication between the LANs was established.

## Static Routing Characteristics

Static routes are manually configured by a network administrator.

Important static routing characteristics include:

- Routes do not change unless they are manually updated.
- No routing protocol traffic is generated.
- Static routes use fewer router resources than dynamic routing protocols.
- Static routes provide predictable forwarding paths.
- Static routes are useful in small or stable networks.
- A failed link may require manual route changes when no backup route exists.

## Troubleshooting Process

The following steps can be used when static routing does not work:

1. Verify the IP addresses and subnet masks.
2. Confirm that router interfaces are enabled.
3. Verify the end-device default gateways.
4. Check directly connected routes with `show ip route`.
5. Confirm that the correct destination network and next-hop address were used.
6. Ping the next-hop router interface.
7. Ping the remote router LAN interface.
8. Ping the remote end device.
9. Review the running configuration for incorrect or missing routes.

## Verification Commands

The following Cisco IOS commands can be used to verify and troubleshoot static routing:

```console
show ip route
show ip route static
show ip interface brief
show running-config
ping 192.168.20.2
ping 192.168.30.1
ping 192.168.30.10
```

The configured static routes can also be reviewed with:

```console
show running-config | include ip route
```

## Results

After static routing was configured:

- The NY router gained a route to the `192.168.30.0/24` network.
- The LA router gained a route to the `192.168.10.0/24` network.
- Static routes appeared in the routing tables with the letter `S`.
- PC1 successfully reached the remote router and PC2.
- PC2 successfully reached PC1.
- End-to-end communication between the two LANs was established.

## Skills Demonstrated

- Cisco Packet Tracer network configuration
- IPv4 addressing and subnetting
- Cisco IOS command-line configuration
- Static route configuration
- Next-hop address selection
- Routing-table analysis
- Administrative distance interpretation
- ICMP connectivity testing
- Structured network troubleshooting

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 2901 routers
- Cisco 2960 switches
- Cisco IOS CLI
- IPv4
- Static routing
- ICMP ping testing

## Key Takeaways

This lab demonstrated how static routes provide routers with paths to networks that are not directly connected.

Before the routes were added, the NY and LA routers only knew about their local networks. After a static route was configured on each router, the remote LANs appeared in the routing tables, and PC1 and PC2 could communicate successfully.

Static routing provides a simple and predictable routing method, but routes must be manually maintained when the network changes.

---

## Lab Documentation

The complete lab report includes the rationale for using static routes, initial routing table verification, static route configuration, routing table validation, and connectivity testing.

📄 **[View the Cisco Packet Tracer Static Routing Lab](https://github.com/user-attachments/files/30032138/Cisco.Packet.Tracer.Static.Routing.Lab.pdf)**
