# 🖥️ Meow — Hack The Box

## Machine Information

- **Platform:** Hack The Box
- **Machine Name:** Meow
- **Operating System:** Linux

---

## Introduction

Meow is a beginner-friendly Linux machine available in the
Starting Point section of Hack The Box.

This machine introduces some fundamental concepts of
penetration testing and provides an opportunity to practice
basic networking and Linux skills.

---

## Environment Setup

Before starting the assessment, I needed to establish a
connection to the Hack The Box lab network.

Hack The Box provides two main options for connecting to
the lab environment:

- **Pwnbox:** A preconfigured virtual machine accessible
  directly through a web browser.
- **OpenVPN:** An alternative that allows users to connect
  using their own virtual machines.

For this assessment, I chose Pwnbox because it provides
a ready-to-use environment without requiring additional
local configuration.

After launching Pwnbox, I started the Meow machine and
obtained its assigned IP address.

---

## Step 1: Network Enumeration

I started by using Nmap, a powerful tool for network
discovery and enumeration.

I used the following command to identify the services
running on the target machine.

### Command

```bash
nmap -sV 10.129.18.253
```

### Output

```text
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 11:13 -0500
Nmap scan report for 10.129.18.253
Host is up (0.27s latency).
Not shown: 999 closed tcp ports (reset)

PORT     STATE    SERVICE    VERSION
23/tcp   open     telnet     Linux telnetd

Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed.
Please report any incorrect results at https://nmap.org/submit/ .

Nmap done: 1 IP address (1 host up) scanned in 13.03 seconds
```

---

## Step 2: Telnet Enumeration

Based on the Nmap results, I discovered that port 23
was open and running the Telnet service.

I decided to check the Telnet help menu to understand
the available options.

### Command

```bash
telnet --help
```

### Output

```text
Usage: telnet [OPTION...] [HOST [PORT]]

Login to remote system HOST
(optionally, on service port PORT)

General options:

  -4, --ipv4                 use only IPv4
  -6, --ipv6                 use only IPv6
  -8, --binary               use an 8-bit data transmission
  -a, --login                attempt automatic login
  -b, --bind=ADDRESS         bind to specific local ADDRESS
  -c, --no-rc                do not read the user's .telnetrc file
  -d, --debug                turn on debugging
  -e, --escape=CHAR          use CHAR as an escape character
  -E, --no-escape            use no escape character
  -K, --no-login             do not automatically login
  -l, --user=USER            attempt automatic login as USER
  -L, --binary-output        use an 8-bit data transmission
                             for output only
  -n, --trace=FILE           record trace information into FILE
  -r, --rlogin               use a user-interface similar to rlogin

Encryption control:

  -x, --encrypt              encrypt the data stream, if possible

Authentication and Kerberos options:

  -k, --realm=REALM          obtain tickets for the remote host
                             in REALM instead of the remote
                             host's realm
  -X, --disable-auth=ATYPE   disable type ATYPE authentication

  -?, --help                 give this help list
      --usage                give a short usage message
  -V, --version              print program version

Mandatory or optional arguments to long options are also
mandatory or optional for any corresponding short options.

Report bugs to <bug-inetutils@gnu.org>.
```

---

## Step 3: Initial Access

At this stage, I examined the authentication behavior
of the Telnet service.

### Connection

```text
telnet -l root 10.129.18.253
Trying 10.129.18.253...
Connected to 10.129.18.253.
Escape character is '^]'.
```

### Output

```text
Welcome to Ubuntu 20.04.2 LTS (GNU/Linux 5.4.0-77-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Sat 19 Dec 2026 04:20:14 PM UTC

  System load:           0.0
  Usage of /:            41.7% of 7.75GB
  Memory usage:          4%
  Swap usage:            0%
  Processes:             135
  Users logged in:       0
  IPv4 address for eth0: 10.129.18.253
  IPv6 address for eth0: dead:beef::a0de:adff:fecc:e521

 * Super-optimized for small spaces - read how we shrank the memory
   footprint of MicroK8s to make it the smallest full K8s around.

   https://ubuntu.com/blog/microk8s-memory-optimisation

75 updates can be applied immediately.
31 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable


The list of available updates is more than a week old.
To check for new updates run: sudo apt update
Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

```

The connection was successful, and I noticed that the
system granted administrative access without prompting
for a password.

I also located the flag file, completing the machine.

```text
root@Meow:~# ls
flag.txt  snap
root@Meow:~# cat flag.txt
```

---

## Step 4: Lessons Learned

- Avoid exposing Telnet services unnecessarily.
- Avoid using default credentials.
- Ensure that privileged accounts are protected by
  proper authentication mechanisms.
