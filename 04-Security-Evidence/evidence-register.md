Cybersecurity Assessment – Evidence Register

1. Purpose

This register records the evidence collected during the Telecom & IT Infrastructure Cybersecurity Assessment.

Each evidence item is linked to its relevant assessment test to maintain traceability, accuracy and reproducibility.

2. Evidence Register

Evidence ID

Related Test

Evidence Description

Source / Tool

Observation

Result

EV-01

T01 / N01

EV-01 — Routing verification

Parameter	Observed value
Default gateway	10.10.10.1
Interface	eth0
Connected network	10.10.10.0/24
Student PC IP	10.10.10.10

Technical interpretation:

The Student PC has a valid default route pointing to the expected firewall gateway. Its interface is UP, but gateway connectivity remains unverified because the ping produced no reply.

EV-02

T01 / N02

EV-02 — Firewall configuration review

The forwarding chain contains:

1. established,related accept — permits established and related traffic.

3. Web Server 10.10.20.10 to Database 10.10.30.10, TCP port 5432 — explicitly permitted.

4. drop — drops all unmatched forwarded traffic reaching this rule.

Important:

The Student-to-Administration traffic does not match the specific Web-to-Database allow rule. The final DROP rule is therefore configured to drop that forwarded traffic, assuming it traverses this chain.

EV-03 — Administration-to-management connectivity

Technical interpretation:

- Switch interfaces were previously observed as UP.
- Administration PC and Management PC had IP configurations.
- The switch MAC address table remains empty.
- The PCs' neighbour tables were also empty.
- Ping connectivity was not established.

Not Verified

We cannot conclude that the network is secure or insecure from this result. The Layer 2 connectivity test remains unverified.

EV-04

T01 / N04

EV-04 — Network configuration review

We have now verified:

Component	Address	Gateway	Status

Web Server	10.10.20.10/24	10.10.20.1	Verified
Database Server	10.10.30.10/24	10.10.30.1	Verified
Database TCP listener	Port 5432	—	Listening

Database Server:~$ ip address show

1: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    link/ether 02:00:00:00:00:03 brd ff:ff:ff:ff:ff:ff
    inet 10.10.30.10/24 scope global eth0
    
Database Server:~$ ip route show

default via 10.10.30.1 dev eth0
10.10.30.0/24 dev eth0 proto kernel scope link src 10.10.30.10

Assessment conclusion:

Both servers have correct interface and default-route configurations. The database listener is active. However, the Web-to-Database TCP connection remains inconclusive because Netcat produced no visible result.

EV-05

T01 / N05

Firewall forwarding configuration

Technical interpretation:

Rule	Interpretation

Input policy: 
ACCEPT	Traffic destined for the firewall is accepted by default.
Forward policy: 
ACCEPT	The chain's default policy is ACCEPT.

Established/related ACCEPT	Existing related connections are permitted.

Web 10.10.20.10 → Database 10.10.30.10, TCP 5432 ACCEPT	
This specific application traffic is permitted.

Final DROP	All other forwarded traffic that reaches this rule is dropped.

Output policy: ACCEPT	Traffic originating from the firewall is accepted by default.

Important security observation: 

Although the forward-chain policy is ACCEPT, the final unconditional DROP rule effectively restricts unmatched forwarded traffic. 

The input and output chains remain permissive.

Configuration Verified; Enforcement Not Fully Tested

EV-06

T01 / N05

IPv4 forwarding and routing configuration

Firewall:~$ sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1

NetSim

Interpretation: 

IPv4 forwarding is enabled on the simulated firewall. 

This allows the system to route IPv4 packets between its network interfaces, subject to routing and firewall rules.

EV-06 — Routing table verification

Network	Interface	Gateway/interface IP

Student 10.10.10.0/24	eth0	10.10.10.1

Web Server 10.10.20.0/24	eth1	10.10.20.1

Database 10.10.30.0/24	eth2	10.10.30.1

Administration 10.10.40.0/24	eth3	10.10.40.1

Four connected routes verified

Technical interpretation: 

The firewall has connected routes for all four network segments. 

This confirms the routing configuration, but does not independently prove end-to-end connectivity between the networks.

| EV-07 | IAM-02 | Password security control review | Official documentation / assessment review | Password policy requirements reviewed; actual system enforcement not tested | Documentary Review |

| EV-08 | IAM-03 | MFA requirements and phishing-resistant authentication review | NIST, CISA and FIDO Alliance official documentation | MFA criteria reviewed; actual deployment and enforcement not tested | Documentary Review |

Important: This is documentary evidence, not proof that a live system enforces the password controls.

3. Evidence Recording Requirements

Each evidence item should contain:

Unique Evidence ID.

Related assessment test ID.

Evidence description and objective.

Source or tool used.

Actual observation or test output.

Test result and interpretation.

Screenshot or supporting file reference, where available.

Date of evidence collection, where recorded.

4. Evidence Quality and Handling

Evidence must be:

Relevant to the assessment objective.

Accurate and based on actual observations.

Clearly labelled and traceable.

Reproducible where practical.

Preserved in its original form.

5. Result Classification

Result

Meaning

Verified

The expected result was supported by observed evidence.

Partially Verified

Some expected conditions were observed, but the complete test was not established.

Inconclusive

Available evidence was insufficient to determine the outcome.

Not Verified

The test could not be completed or the required result could not be established.

Configuration Verified

The relevant configuration was observed, but enforcement was not necessarily demonstrated.

6. Assessment Limitations

This evidence register relates to an educational assessment conducted using a simulated network environment and browser-based resources.

Simulation limitations may affect connectivity tests and the availability of detailed traffic evidence.

Configuration observations must not be presented as proof of successful security enforcement.

7. Conclusion

This evidence register provides a traceable record of the observations collected during the cybersecurity assessment.

It supports technical findings, risk evaluation and security recommendations while distinguishing confirmed results from incomplete or unverified tests.
