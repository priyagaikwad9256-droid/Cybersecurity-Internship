
# DNS Reconnaissance Practicals

## Objective
To understand DNS (Domain Name System) and learn how to collect domain information using Linux DNS tools.

## Tools Used
- Ubuntu on WSL2
- nslookup
- host
- dig

## Target Domain
google.com

## Practicals Covered

### 1. NSLOOKUP
- Basic DNS lookup
- A Record lookup
- AAAA Record lookup
- MX Record lookup
- NS Record lookup
- TXT Record lookup
- SOA Record lookup
- CNAME lookup
- Reverse DNS lookup

### 2. HOST Commands
- Domain IP lookup
- MX Record lookup
- NS Record lookup
- TXT Record lookup
- PTR Record lookup

### 3. DIG Commands
- Basic DNS lookup
- A and AAAA Records
- MX and NS Records
- TXT and CAA Records
- SOA and CNAME Records
- Reverse DNS lookup
- DNSKEY lookup
- DNSSEC query
- DNS Trace
- Query using specific DNS servers
- DNS over TCP
- Short output using +short
- Filtered output using +noall +answer

## Important Commands

```bash
nslookup google.com
dig google.com
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
dig google.com TXT
dig google.com SOA
dig google.com CAA
dig -x 8.8.8.8
dig google.com +trace
dig @1.1.1.1 google.com
dig google.com +tcp
dig google.com +short
dig google.com +dnssec
```

## Learning Outcome

Learned how DNS works and how to retrieve domain information using nslookup, host, and dig commands. Practiced identifying different DNS record types and querying DNS servers.

## Safety Note

These practicals were performed for educational purposes using publicly available DNS information.
