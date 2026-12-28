T01 – Network Security Assessment

1. Assessment Overview

Project: Telecom & IT Infrastructure Cybersecurity Assessment

Assessment ID: T01

Assessment Area: Network Security

Environment: Simulated University IT Infrastructure

Assessment Type: Network Architecture and Security Control Review

2. Objective

To evaluate network segmentation, communication boundaries and access restrictions between student, administration and server networks.

3. Scope

The assessment covers:

Student network

Administration network

Router and gateway

Core network switch

Firewall

Web server

Database server

4. Assessment Criteria

Test ID

Security Check

Expected Secure Condition

N01

Student-to-database access

Direct access denied

N02

Student-to-administration access

Unauthorised access denied

N03

Administration-to-management access

Authorised access permitted

N04

Web-server-to-database access

Only authorised application traffic permitted

N05

Unnecessary inter-network traffic

Restricted by security policies

5. Assessment Method

Review the network architecture diagram.

Identify separate network zones.

Identify communication paths.

Examine the intended firewall restrictions.

Compare the architecture against expected security conditions.

Record observations and evidence.

6. Preliminary Observations

Observation ID

Observation

Security Significance

OBS-01

Student and administration networks are represented separately.

Supports logical separation

OBS-02

Firewall is positioned before the internal network switch.

Provides a central security enforcement point

OBS-03

Web server communicates with database server.

Requires restricted application access

OBS-04

Database is represented in a protected server zone.

Supports database isolation

These observations describe the proposed architecture. They do not independently prove that the controls are implemented or effective.

7. Test Results

## 7. Test Results

Environment: NetSim browser-based network simulation.

### 7.1 N01 – Student-to-Database Access

**Objective:** Verify whether the Student PC can access the Database Server without authorisation.

N01 - EV-01

| Test | Command / Evidence | Observation |
|---|---|---|
| Student gateway | `ping 10.10.10.1` | One ping reply observed |
| Student-to-database ICMP | `ping 10.10.30.10` | Command remained waiting; no conclusive result |
| Student-to-database TCP | `nc -z -w 3 10.10.30.10 5432` | No visible response |
| Connection tracking | `conntrack -L` | TCP NEW connection attempt observed from 10.10.10.10 to 10.10.30.10:5432 |

**Assessment:** Student-to-database access restriction remains unverified. The observed NEW connection state does not independently establish whether the connection was accepted or blocked.

### 7.2 N02 – Student-to-Administration Access

Objective: Assess whether the Student PC can access the Administration network without authorisation.

N02 – EV-02

Test

Command / Evidence

Observation

Student-to-administration ICMP

ping 10.10.40.10

Command displayed no conclusive response.

Firewall forwarding policy

nft list ruleset

Final DROP rule present in the forwarding chain.

Connection tracking

conntrack -L

No conclusive Student-to-Administration connection result established.

Assessment: 

Student-to-Administration access restriction remains inconclusive. The firewall configuration suggests that unmatched forwarded traffic should be dropped, but effective enforcement was not demonstrated.

### 7.3 N03 – Administration-to-Management Access

Objective: Verify whether authorised communication between the Administration PC and Management PC can be established.

N03 – EV-03

Test

Command / Evidence

Observation

Administration PC interface

ip address show

Interface UP with configured IP address 10.10.40.10/24.

Management PC interface

ip address show

Interface UP with configured IP address 10.10.40.20/24.

Switch port status

NetSim Switch Inspector

Connected ports reported UP.

Switch MAC address table

NetSim Switch Inspector

MAC address table remained empty.

Neighbour discovery

ip neigh

No neighbour entries observed.

Administration-to-Management ICMP

ping 10.10.40.20

No conclusive response observed.

Assessment: 

Administration-to-Management connectivity could not be verified. Although both PCs had configured IP addresses and the switch ports were UP, Layer 2 connectivity was not established in the simulation.

### 7.4 N04 – Web-Server-to-Database Access

**Objective:** Verify authorised application communication between the Web Server and Database Server.

N04 - EV-04

| Test | Command / Evidence | Observation |
|---|---|---|
| Web Server gateway | `ping 10.10.20.1` | Successful |
| Database gateway | `ping 10.10.30.1` | Successful |
| Web-to-database ICMP | `ping 10.10.30.10` | One ping reply observed |
| Database service | `ss -tlnu` | TCP port 5432 listening |
| Firewall rule | `nft list ruleset` | Allow rule for TCP port 5432 present |
| Connection tracking | `conntrack -L` | Multiple TCP NEW entries observed from 10.10.20.10 to 10.10.30.10:5432 |

**Assessment:** "Basic IP connectivity and database service availability were observed. Successful TCP application connectivity was not conclusively established."

### 7.5 N05 – Firewall Forwarding and Routing Configuration

N05 - EV-05 and EV-06

Test ID

Security Check

Evidence / Observation

Result

N05

Unnecessary inter-network traffic

Firewall forwarding rules reviewed; IPv4 forwarding enabled; four connected routes observed; final drop rule present.

Configuration verified; enforcement not fully tested.

### 7.6 Firewall Configuration Verification

| Verification | Observed Result |
|---|---|
| Firewall eth0 | 10.10.10.1/24 – UP |
| Firewall eth1 | 10.10.20.1/24 – UP |
| Firewall eth2 | 10.10.30.1/24 – UP |
| Firewall eth3 | 10.10.40.1/24 – UP |
| IP forwarding | Enabled (1) |
| Firewall routing table | Four connected networks present |
| Established connection rule | Present |
| Web-to-database TCP 5432 allow rule | Present |
| Final drop rule | Present |
| Forward chain policy | ACCEPT |

Supporting evidence: EV-05 – Firewall forwarding rules; EV-06 – IPv4 forwarding and firewall routing table.

**Assessment:** Firewall addressing, routing and rule configuration were verified. The forward chain has an ACCEPT policy, with a final explicit DROP rule for unmatched traffic.

### 7.7 Overall Test Status

| Test ID | Result |
|---|---|
| N01 – Student-to-database access | Inconclusive |
| N02 – Student-to-administration access | Inconclusive |
| N03 – Administration-to-management access | Not verified |
| N04 – Web-server-to-database access | Partially verified |
| N05 – Unnecessary inter-network traffic | Configuration verified; enforcement not fully tested |

Note: All results are from a simulated environment and do not represent production network testing.

Assessment Notes:

N01: Connectivity and access restriction could not be conclusively established.

N02: The access test did not produce a conclusive result.

N03: Layer 2 connectivity could not be established in the simulation.

N04: IP connectivity and database service availability were observed, but TCP application connectivity was not conclusively demonstrated.

N05: Firewall forwarding rules, IPv4 forwarding and routing configuration were observed. Effective enforcement was not fully tested.

8. Potential Security Risks

Unrestricted communication between network segments.

Unauthorised database access.

Excessive firewall permissions.

Unnecessary exposed network services.

Insufficient network access monitoring.

These are potential risks requiring verification, not confirmed vulnerabilities.

9. Recommendations

Implement separate VLANs or equivalent network segmentation.

Apply least-privilege firewall policies.

Restrict database connections to authorised application services.

Deny unnecessary inter-network communication.

Monitor firewall and network security logs.

Periodically review network access policies.

10. Assessment Conclusion

The network security assessment was conducted using the NetSim browser-based network simulator to review the simulated enterprise IT infrastructure.

The assessment confirmed the following configuration findings:

Firewall interfaces were configured with the intended IP addresses.

Four connected network routes were present in the firewall routing table.

IPv4 forwarding was enabled.

Firewall forwarding rules included an explicit allowance for Web Server-to-Database Server TCP traffic on port 5432.

A final drop rule was present to reject unmatched forwarded traffic.

The Database Server had a TCP listener configured on port 5432.

However, the assessment did not conclusively verify all expected network security controls:

Student-to-Database connectivity and access restrictions remained inconclusive.

Student-to-Administration access restrictions were not conclusively verified.

Administration-to-Management connectivity could not be verified because Layer 2 communication was not established in the simulation.

Web Server-to-Database TCP application connectivity was not conclusively demonstrated.

Effective firewall rule enforcement was not fully tested.

Overall Assessment

The assessment verified important network configuration elements and identified areas requiring further technical validation. The presence of firewall rules and routing configuration provides evidence of intended security controls, but does not independently demonstrate their effective enforcement.

Further testing in a fully functioning network environment is recommended before making definitive conclusions about network segmentation and access-control effectiveness.

**Assessment Status:** Preliminary architecture review completed; selected technical configurations verified; security enforcement testing partially completed.
