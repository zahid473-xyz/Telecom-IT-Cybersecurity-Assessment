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

Student network gateway connectivity

NetSim

One reply was observed from the student gateway. Direct student-to-database connectivity was not conclusively established.

Inconclusive

EV-02

T01 / N02

Student-to-administration network access

NetSim

Student-to-administration connectivity was not conclusively established. Firewall forwarding rules include a final drop rule.

Inconclusive

EV-03

T01 / N03

Administration-to-management connectivity

NetSim

Interfaces and IP configurations were present, but neighbour tables and switch MAC table remained empty.

Not Verified

EV-04

T01 / N04

Web-server-to-database connectivity

NetSim

Gateway and IP reachability observations were obtained. Database TCP port 5432 was listening, but application-level TCP connectivity was not conclusively established.

Partially Verified

EV-05

T01 / N05

Firewall forwarding configuration

NetSim

Established/related traffic is accepted, Web Server to Database TCP port 5432 is permitted, and unmatched forwarded traffic is dropped.

Configuration Verified; Enforcement Not Fully Tested

EV-06

Field	Correct content
Evidence ID	EV-06
Related Test	T01 / N05
Evidence Description	IPv4 forwarding and routing configuration
Source / Tool	NetSim
Observation	IPv4 forwarding was enabled and four connected network routes were observed on the firewall.
Result	Configuration Verified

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

Do not include real passwords, confidential information or unauthorised production data.

Do not claim a test was completed successfully without supporting evidence.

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
