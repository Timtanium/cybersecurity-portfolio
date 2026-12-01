# Project 003: Kali Linux Network Service and Configuration Inspection

## 1. Project Overview

This practical focused on inspecting network services, active sockets, processes, network interfaces, connectivity and routing on a Kali Linux virtual machine.

The objective was to develop practical Linux administration and network investigation skills relevant to SOC operations and troubleshooting.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux Rolling |
| Virtualization | Oracle VirtualBox |
| Network Interface 1 | eth0 — NAT |
| NAT IP Address | 10.0.2.15 |
| NAT Gateway | 10.0.2.2 |
| Network Interface 2 | eth1 — Internal Network |
| Internal IP Address | 192.168.10.10 |
| Ubuntu VM IP | 192.168.10.20 |

## 3. Inspecting Listening Network Services

### Objective
Identify TCP and UDP services listening on the Kali machine.

### Command Used

```bash
sudo ss -tulnp
```
![listening network services](../Screenshots/06-kali-network-service-inspection/sudo%20ss%20tulnp.PNG)

### Observation

The command returned only the column headings, with no listening TCP or UDP sockets displayed.

This indicated that no TCP or UDP listening sockets were present at the time of inspection.

## 4. Creating and Inspecting a Local HTTP Server

### Objective
Start a temporary HTTP server and examine its network behaviour.

### Command Used

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

![creating a local http server](../Screenshots/06-kali-network-service-inspection/python%20http%20server.PNG)

The Python HTTP server successfully started on port 8080, bound to the loopback address.

### HTTP Request Test

```bash
curl http://127.0.0.1:8080
```

![http request test](../Screenshots/06-kali-network-service-inspection/curl%20http%20request.PNG)

### Observation

The server returned an HTML directory listing showing files and folders in the Kali home directory.

A further HTTP inspection was performed using:

```bash
curl -I http://127.0.0.1:8080
```

![further http inspection](../Screenshots/06-kali-network-service-inspection/curl%20http%20response%20headers.PNG)

The server returned an HTTP 200 OK response.

A verbose request was also performed:

```bash
curl -v http://127.0.0.1:8080
```

![verbose request](../Screenshots/06-kali-network-service-inspection/curl%20-v%20http.PNG)

This displayed request and response details, including the HTTP method, host, response status and server information.

### Security Observation

Directory listing can expose filenames and directory structures. This may help an attacker identify potentially sensitive files.

In this practical, the server was bound to 127.0.0.1, restricting access to the local machine rather than listening on the network interfaces.


## 5. Stopping the HTTP Server and Verifying Port Closure

### Objective
Stop the temporary HTTP service and confirm that port 8080 was no longer listening.

The server was stopped using:

```text
Ctrl + C
```

The port was subsequently checked using:

```bash
sudo ss -tulnp | grep 8080
```

![stop http server](../Screenshots/06-kali-network-service-inspection/stop%20python%20server%20and%20verification%20of%20no%20listening%20ports.PNG)

### Observation

The command returned no output, confirming that no listening socket matching port 8080 remained.

## 6. Inspecting Active Network Sockets

### Objective
Identify active TCP and UDP sockets and their associated processes.

### Command Used

```bash
sudo ss -tunap
```

![active network socket](../Screenshots/06-kali-network-service-inspection/active%20connections%20(sudo%20ss%20tunap).PNG)

### Observation

An active UDP socket was identified:

```text
udp ESTAB 0 0 10.0.2.15:68 10.0.2.2:67
users:(("NetworkManager",pid=533,fd=29))
```

The observation showed:

- Local IP: 10.0.2.15
- Local port: 68
- Remote IP: 10.0.2.2
- Remote port: 67
- Associated process: NetworkManager

This was consistent with DHCP communication between the Kali VM and its VirtualBox NAT environment.

UDP uses port 68 for DHCP clients and port 67 for DHCP servers.

The ESTAB label on this UDP socket does not indicate a TCP-style three-way handshake.

## 7. Identifying the Process Associated with the Socket

### Objective
Identify the process responsible for the previously observed UDP socket.

### Command Used

```bash
ps -p 533 -o pid,comm,args
```
![identify process](../Screenshots/06-kali-network-service-inspection/identify%20process%20(ps%20-p%20533...).PNG)

### Observation

The output identified:

```text
PID   COMMAND          ARGS
533   NetworkManager   /usr/sbin/NetworkManager --no-daemon
```

This confirmed that NetworkManager was responsible for the observed socket.

## 8. Inspecting the NetworkManager Service

### Objective
Check the status of the NetworkManager service.

### Command Used

```bash
systemctl status NetworkManager --no-pager
```
![inspect networkmanager](../Screenshots/06-kali-network-service-inspection/networkmanager%20service.PNG)

### Observation

The service status showed:

- Loaded: loaded
- Enabled: enabled
- Active: active (running)
- Main PID: 533

The service logs also showed successful network interface activation and DHCP lease activity.

This confirmed that NetworkManager was running and managing the network interfaces.

## 9. Inspecting Network Interfaces and IP Addresses

### Objective
Identify the network interfaces and their assigned IP addresses.

### Command Used

```bash
ip -br addr
```
![inspect network interfaces](../Screenshots/06-kali-network-service-inspection/network%20interfaces%20&%20ip%20addresses.PNG)

### Observation

| Interface | IP Address | Purpose |
|---|---|---|
| lo | 127.0.0.1/8 | Loopback |
| eth0 | 10.0.2.15/24 | VirtualBox NAT |
| eth1 | 192.168.10.10/24 | Internal Network |

The Kali VM had two active network interfaces configured for different networking purposes.

## 10. Testing Connectivity Between Virtual Machines

### Objective
Verify communication between Kali and Ubuntu over the internal network.

### Command Used

```bash
ping -c 4 192.168.10.20
```
![test connectivity to ubuntu](../Screenshots/06-kali-network-service-inspection/connectivity%20to%20ubuntu.PNG)

### Observation

The test returned:

```text
4 packets transmitted, 4 received, 0% packet loss
```

The average round-trip time was approximately 0.710 ms.

This confirmed successful ICMP communication between the Kali and Ubuntu virtual machines.

## 11. Inspecting the Routing Table

### Objective
Understand how Kali determines where to send network traffic.

### Command Used

```bash
ip route
```
![inspect routing table](../Screenshots/06-kali-network-service-inspection/route%20table.PNG)

### Observed Routes

```text
default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100

10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100

192.168.10.0/24 dev eth1 proto kernel scope link src 192.168.10.10 metric 101
```

### Interpretation

- The default route directs traffic for destinations without a more specific route through gateway 10.0.2.2 using eth0.
- The 10.0.2.0/24 network is directly connected through eth0.
- The 192.168.10.0/24 network is directly connected through eth1.

## 12. Verifying Route Selection

### External Destination

Command:

```bash
ip route get 8.8.8.8
```
![verify route selection](../Screenshots/06-kali-network-service-inspection/how%20kali%20chooses%20a%20route.PNG)

Observed result:

```text
8.8.8.8 via 10.0.2.2 dev eth0 src 10.0.2.15
```

This confirmed that external traffic uses the NAT interface and gateway.

### Internal Destination

Command:

```bash
ip route get 192.168.10.20
```
#
Evidence could be seen in the screenshot above

Observed result:

```text
192.168.10.20 dev eth1 src 192.168.10.10
```

This confirmed that traffic destined for Ubuntu uses the internal network interface directly.

## 13. Key Learning Outcomes

Through this practical, I gained hands-on experience in:

- Inspecting listening TCP and UDP services.
- Starting and stopping a temporary HTTP server.
- Identifying network ports and active sockets.
- Examining HTTP requests and responses using curl.
- Understanding the security implications of directory listing.
- Identifying processes associated with network sockets.
- Checking Linux service status using systemctl.
- Inspecting network interfaces and IP configurations.
- Testing connectivity between virtual machines.
- Understanding Linux routing tables.
- Verifying route selection for internal and external destinations.

## 14. Conclusion

This practical improved my understanding of Linux network administration and basic network investigation.

I learned how to identify active network sockets, associate network activity with processes, inspect system services and understand how Linux selects routes for different destinations.

These skills provide a foundation for investigating network behaviour, troubleshooting connectivity issues and analysing endpoint activity in a SOC environment.

## 15. Evidence and Screenshots

Screenshots documenting the practical are stored in:

`Networking/Screenshots/06-kali-network-service-inspection/`

The evidence includes terminal outputs showing service inspection, HTTP server activity, socket analysis, process identification, network configuration, connectivity testing and route selection.
