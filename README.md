# IKB21403 Vulnerability Analysis  
## Chapter 5 Enumeration Lab — Technical Report

| Field | Details |
|---|---|
| Student Name | Muhammad Asyraf Hakim Bin Maznan |
| Student ID | 52215125013 |
| Class | L01-B04 |
| Lab | Chapter 5 Enumeration |
| Target Machine | Metasploitable 2 |
| Target IP Address | `192.168.56.104` |
| Attacker Machine | Kali Linux |

---

## 1. Introduction

This report documents the enumeration process performed against a Metasploitable 2 victim machine. The objective of this lab is to perform at least 10 enumeration challenges using common network enumeration tools such as Nmap, FTP, Netcat, Enum4linux, Showmount, and Rpcinfo.

The target machine used for this lab was Metasploitable 2. Its IP address was identified using the `ifconfig` command.

![Metasploitable IP Address](screenshots/metasploitable-ip.png)

---

## 2. Summary of Completed Challenges

| No. | Challenge | Tool / Command Used | Status |
|---|---|---|---|
| 1 | Challenge 2 — Fast Nmap Scan | `nmap -F` | Completed |
| 2 | Challenge 5 — TTL OS Fingerprinting | `ping` | Completed |
| 3 | Challenge 9 — FTP Banner | `nc` | Completed |
| 4 | Challenge 10 — Anonymous FTP Login | `ftp` | Completed |
| 5 | Challenge 11 — SMB NSE Enumeration | `nmap --script smb-*` | Completed |
| 6 | Challenge 12 — Enum4linux | `enum4linux -a` | Completed |
| 7 | Challenge 13 — NFS Exports | `showmount -e` | Completed |
| 8 | Challenge 16 — Version Detection | `nmap -sV` | Completed |
| 9 | Challenge 17 — OS Detection | `nmap -O` | Completed |
| 10 | Challenge 19 — RPC Info | `rpcinfo -p` | Completed |

---

# Challenge 2 — Fast Nmap Scan

## Command Used

```bash
nmap -F 192.168.56.104
```

## Screenshot

![Challenge 2 - Fast Nmap Scan](screenshots/challenge-02-fast-nmap-scan.png)

## Result

The fast Nmap scan discovered multiple open TCP ports on the Metasploitable 2 victim machine. The open services included:

- FTP on port `21`
- SSH on port `22`
- Telnet on port `23`
- SMTP on port `25`
- DNS on port `53`
- HTTP on port `80`
- RPCBind on port `111`
- NetBIOS/SMB on ports `139` and `445`
- NFS on port `2049`
- MySQL on port `3306`
- PostgreSQL on port `5432`
- VNC on port `5900`
- X11 on port `6000`
- AJP13 on port `8009`

## Interpretation

The scan confirms that the target exposes many network services. Each open port represents a possible service that can be enumerated further. This scan is useful as an initial reconnaissance step because it quickly identifies which services are available on the target.

---

# Challenge 5 — TTL OS Fingerprinting

## Command Used

```bash
ping 192.168.56.104
```

## Screenshot

![Challenge 5 - TTL OS Fingerprinting](screenshots/challenge-05-ttl-os-fingerprinting.png)

## Result

The target responded successfully to ICMP echo requests. The replies showed a TTL value of `64`.

## Interpretation

A TTL value of `64` commonly indicates a Linux or Unix-based operating system. Based on the TTL result, the target machine is likely running Linux/Unix. This matches the Metasploitable 2 victim machine.

---

# Challenge 9 — FTP Banner

## Command Used

```bash
nc 192.168.56.104 21
```

## Screenshot

![Challenge 9 - FTP Banner](screenshots/challenge-09-ftp-banner.png)

## Result

The FTP service responded with the following banner:

```text
220 (vsFTPd 2.3.4)
```

## Interpretation

The FTP service is running on port `21`, and the banner reveals that the FTP server software is `vsFTPd 2.3.4`. Banner grabbing is useful because exposed service versions can help identify outdated or vulnerable services during enumeration.

---

# Challenge 10 — Anonymous FTP Login

## Command Used

```bash
ftp 192.168.56.104
```

## Screenshot

![Challenge 10 - Anonymous FTP Login](screenshots/challenge-10-anonymous-ftp-login.png)

## Result

The FTP service allowed login using the username:

```text
anonymous
```

After logging in, the `pwd` command showed the current remote directory as:

```text
/
```

The `ls` command was also used to list directory contents.

## Interpretation

Anonymous FTP login is enabled on the target. This means the FTP server allows access without a normal user account. Even though no files were listed in the root directory, the successful login confirms that anonymous FTP access is allowed.

---

# Challenge 11 — SMB NSE Enumeration

## Commands Used

```bash
nmap --script smb-os-discovery -p445 192.168.56.104
nmap --script smb-enum-users -p445 192.168.56.104
```

## Screenshot 1 — SMB OS Discovery

![Challenge 11 - SMB OS Discovery](screenshots/challenge-11-smb-os-discovery.png)

## Screenshot 2 — SMB User Enumeration

![Challenge 11 - SMB Enum Users](screenshots/challenge-11-smb-enum-users.png)

## Result

The SMB OS discovery script identified the target as:

```text
OS: Unix (Samba 3.0.20-Debian)
Computer name: metasploitable
Domain name: localdomain
FQDN: metasploitable.localdomain
```

The SMB user enumeration script discovered multiple local user accounts, including:

```text
root
msfadmin
user
postgres
mysql
daemon
bin
ftp
mail
nobody
service
www-data
```

## Interpretation

The SMB NSE enumeration revealed both system information and user account information from the SMB service. This is useful during enumeration because SMB can expose usernames, hostnames, domain or workgroup details, and operating system information.

---

# Challenge 12 — Enum4linux

## Command Used

```bash
enum4linux -a 192.168.56.104
```

## Screenshot

![Challenge 12 - Enum4linux Users](screenshots/challenge-12-enum4linux-users.png)

## Result

Enum4linux discovered several local user accounts on the target, including:

```text
root
msfadmin
user
postgres
mysql
www-data
ftp
tomcat55
daemon
bin
mail
nobody
syslog
proxy
service
```

## Interpretation

Enum4linux successfully gathered SMB enumeration information from the target. The discovered user accounts are useful because usernames can support further enumeration, access testing, and security assessment activities in an authorized lab environment.

---

# Challenge 13 — NFS Exports

## Command Used

```bash
showmount -e 192.168.56.104
```

## Screenshot

![Challenge 13 - NFS Exports](screenshots/challenge-13-nfs-exports.png)

## Result

The command displayed the following NFS export:

```text
Export list for 192.168.56.104:
/ *
```

## Interpretation

The result shows that the target exports the root directory `/` through NFS. The asterisk `*` indicates that the export is broadly available according to the NFS export configuration. This is important because exposed NFS shares may allow remote users to browse or mount shared directories.

---

# Challenge 16 — Version Detection

## Command Used

```bash
nmap -sV 192.168.56.104
```

## Screenshot

![Challenge 16 - Version Detection](screenshots/challenge-16-version-detection.png)

## Result

The version detection scan identified multiple open services and their software versions, including:

| Port | Service | Version |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | Telnet | Linux telnetd |
| 25/tcp | SMTP | Postfix smtpd |
| 53/tcp | DNS | ISC BIND 9.4.2 |
| 80/tcp | HTTP | Apache httpd 2.2.8 |
| 139/tcp | SMB | Samba smbd 3.X - 4.X |
| 445/tcp | SMB | Samba smbd 3.X - 4.X |
| 3306/tcp | MySQL | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | PostgreSQL | PostgreSQL DB 8.3.x |
| 5900/tcp | VNC | VNC protocol 3.3 |
| 8180/tcp | HTTP | Apache Tomcat/Coyote JSP engine 1.1 |

## Interpretation

Version detection reveals the exact software and service versions running on the target. This information is useful because outdated versions may contain known vulnerabilities. The result confirms that the target exposes many identifiable services.

---

# Challenge 17 — OS Detection

## Command Used

```bash
sudo nmap -O 192.168.56.104
```

## Screenshot

![Challenge 17 - OS Detection](screenshots/challenge-17-os-detection.png)

## Result

The Nmap OS detection scan identified the target as a Linux-based system:

```text
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop
```

## Interpretation

The OS detection result indicates that the victim machine is running a Linux operating system. This matches the Metasploitable 2 machine used as the target. OS detection is useful because it helps narrow down the type of system being tested and guides further enumeration.

---

# Challenge 19 — RPC Info

## Command Used

```bash
rpcinfo -p 192.168.56.104
```

## Screenshot

![Challenge 19 - RPC Info](screenshots/challenge-19-rpc-info.png)

## Result

The `rpcinfo` command displayed RPC services running on the target, including:

```text
portmapper
status
nfs
nlockmgr
mountd
```

Several of these services were available over both TCP and UDP.

## Interpretation

The result shows that the target is running RPC-based services, including NFS-related services such as `nfs` and `mountd`. This confirms that RPC enumeration can reveal network file sharing and related services exposed by the target.

---

# 3. Overall Findings

The enumeration process showed that the Metasploitable 2 target is highly exposed and runs many network services. The most important findings were:

- The target IP address is `192.168.56.104`.
- The operating system is likely Linux/Unix.
- FTP is running and reveals the version `vsFTPd 2.3.4`.
- Anonymous FTP login is allowed.
- SMB is running through Samba.
- SMB enumeration revealed usernames and host information.
- NFS exports are available.
- RPC services are exposed.
- Nmap version detection revealed many outdated service versions.
- OS detection identified the target as Linux 2.6.x.

---

# 4. Conclusion

This lab successfully completed 10 enumeration challenges against the Metasploitable 2 victim machine. The enumeration results revealed open ports, service versions, operating system details, SMB information, anonymous FTP access, NFS exports, and RPC services.

The results show why enumeration is an important stage in vulnerability analysis. By collecting service, version, user, and system information, an analyst can better understand the target environment and identify possible areas for further security testing.