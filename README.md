# security-analyst
# Basic Network Scanning with Nmap

## Objective

To perform a basic network scan using Nmap and identify open ports and services running on the target machine.

## Tool Used

* Nmap 7.99
* Windows 11

## Commands Used

### Find IP Address


ipconfig


### Scan Target


nmap -sV localhost


## Results

The scan identified open ports and running services on the target machine.

### Common Ports

#### Port 135 - MSRPC

Used by Microsoft Remote Procedure Call services.

#### Port 139 - NetBIOS

Used for Windows file and printer sharing.

#### Port 445 - SMB

Used for Microsoft file sharing services.

## Conclusion

Nmap successfully detected open ports and services running on the target system. Understanding open ports helps security analysts identify potential attack surfaces and secure exposed services.
