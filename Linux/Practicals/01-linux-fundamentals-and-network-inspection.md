
# Project 004: Linux Fundamentals and System Investigation

## 1. Project Overview

This practical project demonstrates foundational Linux administration and system investigation skills relevant to a Security Operations Centre (SOC) Analyst.

The exercises were performed using Kali Linux running in a VirtualBox virtual machine.

## 2. Learning Objectives

- Navigate the Linux filesystem.
- Create, inspect, copy, move and rename files.
- Understand Linux file permissions.
- Inspect system logs using journalctl.
- Investigate authentication-related events.
- Examine SSH service status.
- Identify listening sockets and network connections.
- Inspect network interfaces and routing tables.
- Verify network route selection.

## 3. Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Virtualisation | Oracle VirtualBox |
| User | timmy |
| Internal interface | eth1 |
| NAT interface | eth0 |
| NAT IP | 10.0.2.15 |
| Internal IP | 192.168.10.10 |
| Internal subnet | 192.168.10.0/24 |

## 4. Practical Exercises

### Exercise 1: Linux Filesystem Navigation

Commands used:

```bash
pwd
ls
ls -la
cd /var/log
pwd
ls -lah
```
![file system navigation](../Screenshots/01-file-management/basic%20commands%201.PNG)
![file system navigation](../Screenshots/01-file-management/basic%20commands%202.PNG)
**Outcome:** Successfully navigated the Linux filesystem and inspected system log directories.

### Exercise 2: File and Directory Management

Commands used:

```bash
mkdir linux-fundamentals-lab
cd linux-fundamentals-lab

touch alert.txt
touch investigation.txt
touch evidence.txt

echo "Suspicious login detected at 02:15 AM" > alert.txt
echo "Source IP: 192.168.10.50" > investigation.txt
echo "Status: Under investigation" > evidence.txt

cat alert.txt
cat investigation.txt
cat evidence.txt
```

![file and directory management](../Screenshots/01-file-management/creation%20of%20linus%20fundamental%20directory.PNG)
![file and directory management](../Screenshots/01-file-management/touch,%20echo,%20cat%20commands.PNG)
**Outcome:** Successfully created files, directories and sample investigation notes.

### Exercise 3: Copying, Moving and Renaming Files

Commands used:

```bash
mkdir evidence

cp alert.txt evidence/
mv investigation.txt incident-notes.txt
mv evidence.txt evidence/

ls -l
ls -l evidence/
```
![file and directory management](../Screenshots/01-file-management/copy,%20move,%20rename%20files.PNG)
**Outcome:** Successfully copied, moved and renamed files.

### Exercise 4: Linux File Permissions

Commands used:

```bash
ls -l alert.txt
chmod 600 alert.txt
chmod 744 alert.txt
chmod 600 alert.txt
ls -l alert.txt
```
![file permission](../Screenshots/02-permissions/file%20permissions(read,write,execute).PNG)
**Permission analysis:**

| Permission | Meaning |
|---|---|
| 600 | Owner read/write; group and others have no access |
| 644 | Owner read/write; group and others read |
| 744 | Owner read/write/execute; group and others read |
| 755 | Owner read/write/execute; group and others read/execute |

**Outcome:** Successfully modified and verified file permissions.

Final permission applied to alert.txt: `600`.

### Exercise 5: Linux System Log Investigation

Commands used:

```bash
sudo ls -lah /var/log
sudo journalctl -n 20 --no-pager
```
![system log investigation](../Screenshots/03-system-logs/list%20of%20log%20files.PNG)
![system log investigation](../Screenshots/03-system-logs/journal%20system%20logs%20inspection.PNG)

Authentication-related search:

```bash
sudo journalctl --no-pager | grep -Ei 'authentication|failed|sudo|session opened|session closed' | tail -n 20
```
![authentication related search](../Screenshots/03-system-logs/authentication%20activity%20investigation.PNG)

More targeted authentication search:

```bash
sudo journalctl --no-pager | grep -Ei 'failed password|authentication failure|invalid user' | tail -n 10
```
![authentication related search](../Screenshots/03-system-logs/checking%20for%20lastb,%20etc%20(3command).PNG)

**Observations:**

- Inspected available Linux log files.
- Retrieved system journal entries.
- Identified sudo and CRON session activity.
- Observed graphical login authentication failures associated with LightDM.
- Distinguished permission warnings from confirmed security incidents.

### Exercise 6: SSH Service Investigation

Commands used:

```bash
sudo journalctl -u ssh --since "7 days ago" --no-pager
systemctl status ssh --no-pager
sudo ss -tlnp | grep ':22'
```
![ssh service investigation](../Screenshots/04-network-inspection/ssh%20authentication%20attempt.PNG)
![ssh service investigation](../Screenshots/04-network-inspection/ssh%20status.PNG)
![ssh service investigation](../Screenshots/04-network-inspection/inspection%20of%20ssh%20listening%20on%20other%20ports.PNG)

**Observations:**

- SSH server software was installed.
- SSH service was inactive.
- SSH was disabled at startup.
- No TCP listening socket matching port 22 was identified.
- No SSH journal entries were returned for the selected seven-day period.

The absence of these entries does not establish that no historical or external SSH attempts occurred.

### Exercise 7: Network Socket Investigation

Commands used:

```bash
sudo ss -tulpn
sudo ss -antup
```
![network socket investigation](../Screenshots/04-network-inspection/inpect%20listening%20services.PNG)
![network socket investigation](../Screenshots/04-network-inspection/inspect%20all%20network%20connections.PNG)

**Observations:**

- No listening TCP or UDP sockets were displayed in the listening-only inspection.
- Identified a DHCP-related UDP socket.
- Observed local address `10.0.2.15` and peer `10.0.2.2`.
- Identified NetworkManager as the associated process.

### Exercise 8: Network Interface Investigation

Command:

```bash
ip -br addr
```
### Exercise 9: Routing Table Investigation
Command:

```bash
ip route
```
![network interface investigation](../Screenshots/04-network-inspection/ip%20addr,%20ip%20route.PNG)

Observed configuration: Exercise 8

| Interface | IPv4 address | Purpose |
|---|---|---|
| lo | 127.0.0.1 | Loopback |
| eth0 | 10.0.2.15/24 | VirtualBox NAT |
| eth1 | 192.168.10.10/24 | Internal lab network |


Observed routes: Exercise 9

- Default gateway: `10.0.2.2` through `eth0`.
- NAT subnet: `10.0.2.0/24` through `eth0`.
- Internal subnet: `192.168.10.0/24` through `eth1`.

### Exercise 10: Route Selection Verification

External destination:

```bash
ip route get 8.8.8.8
```
Internal destination:

```bash
ip route get 192.168.10.20
```
![route selection verification](../Screenshots/04-network-inspection/kali%20verification%20of%20route%20selection.PNG)
Observed route: External

- Gateway: `10.0.2.2`
- Interface: `eth0`
- Source IP: `10.0.2.15`

Observed route: Internal

- Interface: `eth1`
- Source IP: `192.168.10.10`
- No gateway required for the directly connected subnet.

**Outcome:** Successfully verified route selection for external and internal destinations.

## 5. Skills Acquired

- Linux command-line navigation.
- File and directory management.
- Linux access permissions.
- System log inspection.
- Authentication event investigation.
- SSH service assessment.
- Network socket inspection.
- Network interface identification.
- Routing table analysis.
- Basic SOC investigation and evidence interpretation.


## 6. Conclusion

This project provided practical experience with Linux administration and foundational system investigation techniques.

The exercises demonstrated how Linux commands can help security analysts inspect system activity, examine authentication events, identify network services and understand network communication paths.

These skills provide a foundation for more advanced SOC operations, Linux security monitoring and incident investigation.

## 7. Evidence

Screenshots documenting the practical exercises are stored in the project's Screenshots directory.
