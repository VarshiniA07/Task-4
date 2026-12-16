
# Elevate Labs - Cybersecurity Internship

## Task 4: Setup and Use a Firewall on Windows

### Objective
To configure and test basic firewall rules to understand how network traffic is filtered using Windows Defender Firewall.

### Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

### Procedure

#### 1. Opened Windows Defender Firewall
- Opened the Run dialog using Windows + R.
- Entered `wf.msc` to access the firewall configuration.
- Verified that the firewall was enabled.

#### 2. Reviewed Existing Firewall Rules
- Opened the Inbound Rules section.
- Examined the existing firewall rules, protocols, profiles and actions.

#### 3. Created a New Inbound Rule
Created a temporary firewall rule with the following configuration:

| Parameter | Configuration |
|---|---|
| Rule Name | Block Telnet Port 23 |
| Rule Type | Port |
| Protocol | TCP |
| Local Port | 23 |
| Direction | Inbound |
| Action | Block the connection |
| Profiles | Domain, Private and Public |

#### 4. Tested the Connection
Used the following PowerShell command to attempt a local connection to port 23:

`Test-NetConnection -ComputerName 127.0.0.1 -Port 23`

### Test Results

| Parameter | Result |
|---|---|
| Computer Name | 127.0.0.1 |
| Remote Port | 23 |
| PingSucceeded | True |
| TcpTestSucceeded | False |

The TCP connection to port 23 was unsuccessful. However, this result alone does not establish that the firewall caused the failure, as a Telnet service may not have been running.

#### 5. Removed the Temporary Rule
After completing the connection test, the temporary firewall rule was deleted to restore the previous firewall configuration. Existing firewall rules were left unchanged.

### How a Firewall Filters Traffic
A firewall monitors incoming and outgoing network traffic based on predefined security rules. It allows or blocks connections according to parameters such as IP addresses, ports, protocols and applications.

Blocking unnecessary ports helps reduce exposure to unauthorized connections and potential security threats.

### Why Block Port 23?
Port 23 is commonly associated with Telnet. Telnet transmits information without encryption, making it vulnerable to interception. Blocking unnecessary Telnet connections helps improve network security.

### Screenshots
The following screenshots document the practical work:

1. Firewall Overview
2. Existing Inbound Rules - Part 1
3. Existing Inbound Rules - Part 2
4. TCP Port Configuration
5. Created Telnet Block Rule
6. PowerShell Connection Test
7. Removal of Temporary Firewall Rule

### Key Learnings
- Understanding inbound and outbound firewall rules.
- Configuring port-based firewall rules.
- Understanding TCP ports and network traffic filtering.
- Testing local network connectivity using PowerShell.
- Safely removing temporary firewall rules.
- Understanding the security risks associated with Telnet.

### Conclusion
This task provided practical experience in configuring and managing Windows Defender Firewall. I learned how firewall rules control network traffic, how to configure a port-based block rule, and how to perform a basic connectivity test while maintaining the original system configuration.

### Task Status
Practical work completed.
