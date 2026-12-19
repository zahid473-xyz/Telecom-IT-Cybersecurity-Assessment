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

Test ID

Result

Evidence

N01

Not tested

Pending

N02

Not tested

Pending

N03

Not tested

Pending

N04

Not tested

Pending

N05

Not tested

Pending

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

The proposed architecture provides a foundation for network security assessment through logical separation of student, administration and server environments.

Further configuration review and controlled testing are necessary to verify the effectiveness of network segmentation and firewall controls.

Assessment Status: Preliminary architecture review completed; technical verification pending.
