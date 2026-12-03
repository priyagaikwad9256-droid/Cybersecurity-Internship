
# Nmap Network Scanning Practicals

## Objective
To learn basic network scanning and understand how to identify open ports and services using Nmap.

## Tools Used
- Windows 11
- Ubuntu on WSL2
- Nmap 7.98

## Target
127.0.0.1 (Localhost)

## Practicals Covered
1. Check Nmap version
2. Scan localhost
3. Scan specific ports
4. Scan all TCP ports
5. Detect service versions
6. Operating system detection
7. Ping scan
8. TCP SYN scan
9. Service detection using Nmap
10. Network host discovery

## Important Commands

```bash
nmap --version
nmap 127.0.0.1
nmap -p 22,80,443 127.0.0.1
nmap -p- 127.0.0.1
nmap -sV 127.0.0.1
nmap -O 127.0.0.1
nmap -sn 127.0.0.1
nmap -sS 127.0.0.1
```

## Learning Outcome
Learned how to use Nmap for basic network scanning, identify ports, understand service detection, and perform host discovery in a controlled lab environment.

## Safety Note
All scans were performed on localhost (127.0.0.1) for educational purposes.
