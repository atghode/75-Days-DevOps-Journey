
# Day 12 - Linux Networking, DNS, Ports and Firewall

## Learning Objectives

By the end of this session, I learned:

- Basic networking concepts and IP addressing.
- Private IP and Public IP addresses.
- Network interfaces and routing.
- DNS and DNS records.
- TCP, UDP and common network ports.
- Linux networking commands.
- Linux firewall management using firewalld.
- Basic network troubleshooting techniques.

---

## 1. Networking Fundamentals

### What is Computer Networking?

Networking allows computers and servers to communicate and exchange data.

In DevOps, networking is important for:
- Communication between application servers.
- Cloud infrastructure connectivity.
- Container and Kubernetes networking.
- CI/CD pipeline communication.
- Troubleshooting production environments.

### Important Networking Terms

| Term | Description |
|---|---|
| IP Address | Unique network address of a device |
| IPv4 | 32-bit IP addressing |
| IPv6 | 128-bit IP addressing |
| Private IP | Used inside private networks |
| Public IP | Used for communication over the internet |
| Subnet | Logical division of a network |
| CIDR | Represents network address ranges |
| Gateway | Connects a network to other networks |

### Private IP Address Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

---

## 2. Linux Network Interfaces and Commands

A network interface connects a Linux system to a network.

Common interface names:
- eth0
- ens33
- enp0s3
- lo (Loopback)

### Useful Commands

```bash
ip addr
```
Displays IP addresses assigned to network interfaces.

```bash
ip link
```
Displays network interface status.

```bash
ip route
```
Displays the routing table.

```bash
ping -c 4 8.8.8.8
```
Tests network connectivity.

```bash
hostnamectl
```
Displays system hostname and operating system information.

```bash
nmcli
```
Displays NetworkManager connection information.

```bash
ip neigh
```
Displays the neighbor table.

---

## 3. DNS - Domain Name System

### What is DNS?

DNS translates human-readable domain names into IP addresses.

Example:

```text
google.com → IP Address
```

Without DNS, users would need to remember IP addresses instead of domain names.

### How DNS Works

1. User enters a domain name.
2. System checks its local DNS cache.
3. DNS resolver receives the query.
4. DNS resolution proceeds through the DNS hierarchy when necessary.
5. The resolved IP address is returned.
6. The browser connects to the destination server.

### Common DNS Records

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 |
| AAAA | Maps domain to IPv6 |
| CNAME | Alias for another domain |
| MX | Mail server record |
| NS | Name server record |
| TXT | Text information and verification |
| PTR | Reverse DNS lookup |
| SRV | Service location record |

### DNS Commands

```bash
nslookup google.com
```

```bash
dig google.com
```

```bash
dig +short google.com
```

```bash
getent hosts google.com
```

```bash
cat /etc/resolv.conf
```

```bash
cat /etc/hosts
```

On RHEL 9, install DNS troubleshooting utilities when needed:

```bash
sudo dnf install bind-utils
```

---

## 4. Ports and Protocols

### What is a Port?

A port identifies a particular service or application running on a server.

An IP address identifies the system, while the port identifies the service.

### Common Ports Used in DevOps

| Service | Port |
|---|---:|
| SSH | 22 |
| DNS | 53 |
| DHCP | 67, 68 |
| HTTP | 80 |
| HTTPS | 443 |
| MySQL | 3306 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| Jenkins | 8080 |
| Prometheus | 9090 |
| Kubernetes API Server | 6443 |

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Uses acknowledgements | No acknowledgements by default |
| Used by SSH and HTTPS | Used by DNS queries and streaming applications |

### Commands to Check Ports

```bash
ss -tuln
```
Displays listening TCP and UDP ports.

```bash
ss -tulnp
```
Displays listening ports with process information (where permissions allow).

```bash
ss -lntp
```
Displays listening TCP ports and associated processes.

```bash
sudo lsof -i :80
```
Checks which process is using port 80.

```bash
nc -vz example.com 443
```
Tests connectivity to a remote TCP port.

---

## 5. Linux Firewall - firewalld

### What is a Firewall?

A firewall controls incoming and outgoing network traffic based on configured rules.

It helps protect servers by allowing authorized traffic and blocking unwanted traffic.

### What is firewalld?

firewalld is a firewall management service commonly used in RHEL-based Linux distributions.

### Check Firewall Status

```bash
systemctl status firewalld
```

```bash
sudo firewall-cmd --state
```

### Check Firewall Zones

```bash
sudo firewall-cmd --get-zones
```

```bash
sudo firewall-cmd --get-active-zones
```

```bash
sudo firewall-cmd --get-default-zone
```

### View Current Firewall Rules

```bash
sudo firewall-cmd --list-all
```

### Add HTTP and HTTPS Services

Runtime rules:

```bash
sudo firewall-cmd --add-service=http
sudo firewall-cmd --add-service=https
```

Permanent rules:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### Allow a Specific Port

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### Remove a Firewall Rule

```bash
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

**Important:** Runtime rules apply immediately but are not retained after a reload or restart unless made permanent. Permanent changes generally require a reload to become active.

Never modify firewall rules on a remote production server without confirming alternative access. Avoid removing SSH access accidentally.

---

## 6. Network Troubleshooting

### Scenario 1: Website Is Not Opening

Check DNS:

```bash
dig example.com
```

Check connectivity:

```bash
ping -c 4 example.com
```

Check HTTP response:

```bash
curl -I https://example.com
```

### Scenario 2: DNS Is Not Resolving

```bash
cat /etc/resolv.conf
```

```bash
nslookup example.com
```

```bash
getent hosts example.com
```

### Scenario 3: Application Port Is Not Accessible

```bash
ss -tuln
```

```bash
sudo firewall-cmd --list-all
```

Check application service:

```bash
systemctl status application.service
```

### Scenario 4: SSH Connection Problem

```bash
systemctl status sshd
```

```bash
ss -lntp | grep ':22'
```

```bash
sudo firewall-cmd --list-all
```

---

## 7. Practical Lab - RHEL 9

Perform these practicals on the Linux virtual machine.

### Task 1: Network Information

```bash
ip addr
ip link
ip route
hostnamectl
nmcli
```

### Task 2: Test Network Connectivity

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

### Task 3: DNS Testing

```bash
cat /etc/resolv.conf
getent hosts google.com
nslookup google.com
dig google.com
```

### Task 4: Check Listening Ports

```bash
ss -tuln
ss -tulnp
ss -lntp | grep ':22'
```

### Task 5: Inspect Firewall

```bash
systemctl status firewalld
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

**Safety:** These practicals focus on inspection. Do not change network configuration or firewall rules on a remote system without understanding the impact.

---

## 8. Real-World DevOps Applications

Linux networking knowledge is useful for:

- Troubleshooting application connectivity.
- Managing cloud virtual machines.
- Configuring security groups and firewalls.
- Debugging DNS resolution failures.
- Checking application ports.
- Managing Jenkins and Kubernetes connectivity.
- Investigating production deployment issues.

---

## 9. Interview Questions

1. What is an IP address?
2. What is the difference between IPv4 and IPv6?
3. What is the difference between Private IP and Public IP?
4. What is a default gateway?
5. What is DNS?
6. Explain how DNS resolution works.
7. What is the difference between A and AAAA records?
8. What is a CNAME record?
9. What is the purpose of `/etc/resolv.conf`?
10. What is the purpose of `/etc/hosts`?
11. What is a port?
12. What is the difference between TCP and UDP?
13. What is the default SSH port?
14. How do you check listening ports in Linux?
15. What is firewalld?
16. What is the difference between runtime and permanent firewall rules?
17. How do you check firewall status?
18. How would you troubleshoot a website that is not accessible?
19. How do you check whether an application is listening on port 8080?
20. What would you check if DNS resolution failed?

---

## 10. Key Takeaways

- Networking enables communication between systems.
- IP addresses identify devices on a network.
- DNS translates domain names into IP addresses.
- Ports identify services running on servers.
- TCP and UDP are important transport protocols.
- `ss`, `ip`, `dig` and `ping` are useful troubleshooting commands.
- firewalld manages firewall rules on RHEL 9.
- Network troubleshooting is an essential DevOps skill.

---

## 11. Practical Completion Checklist

- [ ] Understood basic networking concepts.
- [ ] Identified private and public IP addresses.
- [ ] Practiced Linux network commands.
- [ ] Understood DNS resolution.
- [ ] Practiced DNS lookup commands.
- [ ] Learned common ports and protocols.
- [ ] Checked listening ports using `ss`.
- [ ] Inspected firewalld status and rules.
- [ ] Practiced basic network troubleshooting.
- [ ] Completed the Day 12 knowledge quiz.

---

## Day 12 Status

**Topic:** Linux Networking - DNS, Ports and Firewall

**Status:** Lesson Delivered - Practical Assessment Pending

**Next Topic:** Day 13 - Linux Troubleshooting: Logs, Disk, Memory and CPU

---

*This documentation is part of my 77-Day DevOps Learning Journey.*
