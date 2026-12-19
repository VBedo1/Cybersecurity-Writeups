# 🖥️ Meow — Hack The Box

## Machine Information

- **Platform:** Hack The Box
- **Machine Name:** Mewo
- **Operating System:** Linux


---
## Introduction

Meow is a beginner-friendly Linux machine available
in the Starting Point section of Hack The Box.

This machine introduces some fundamental concepts
of penetration testing and provides an opportunity
to practice basic networking and Linux skills.

## Environment Setup

Before starting the assessment, I needed to establish
a connection to the Hack The Box lab network.

Hack The Box provides two main options for connecting
to the lab environment:

- **Pwnbox:** A preconfigured virtual machine accessible
  directly through a web browser.
- **OpenVPN:** An alternative that allows users to
  connect using their own virtual machines.

For this assessment, I chose Pwnbox because it provides
a ready-to-use environment without requiring additional
local configuration.

After launching Pwnbox, I started the Meow machine
and obtained its assigned IP address.

## ُ 3. Reconnaissance

we will start by using nmap , Nmap is a very powerful tool for network discovery and enumeration 
I will use this command : 
## nmap -sV <target_Ip>


## 3. Enumeration

telnet --help 
Usage: telnet [OPTION...] [HOST [PORT]]
Login to remote system HOST (optionally, on service port PORT)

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
  -K, --no-login             do not automatically login to the remote system
  -l, --user=USER            attempt automatic login as USER
  -L, --binary-output        use an 8-bit data transmission for output only
  -n, --trace=FILE           record trace information into FILE
  -r, --rlogin               use a user-interface similar to rlogin

 Encryption control:

  -x, --encrypt              encrypt the data stream, if possible

 Authentication and Kerberos options:

  -k, --realm=REALM          obtain tickets for the remote host in REALM
                             instead of the remote host's realm
  -X, --disable-auth=ATYPE   disable type ATYPE authentication

  -?, --help                 give this help list
      --usage                give a short usage message
  -V, --version              print program version

Mandatory or optional arguments to long options are also mandatory or optional
for any corresponding short options.

Report bugs to <bug-inetutils@gnu.org>.
                                                                                                                                                             

## 4. Lessons Learned

Don't Make Telnet opened
Don't use default credentials
