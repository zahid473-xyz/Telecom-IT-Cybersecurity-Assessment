Cybersecurity Assessment Methodology and Test Plan

1. Assessment Purpose

The purpose of this assessment is to identify and evaluate potential security weaknesses in a simulated enterprise IT infrastructure and student portal environment.

The assessment focuses on network security, identity and access management, web application security, data protection and security monitoring.

2. Assessment Approach

The assessment follows five stages:

Define objectives and scope.

Identify infrastructure assets and security controls.

Perform controlled security tests using simulated scenarios and documented evidence.

Analyse results and evaluate risks.

Develop security recommendations and prepare the final report.

3. Assessment Scope

The assessment covers:

Network architecture and segmentation.

Firewall security principles.

Administrator authentication and MFA.

Web application access control.

HTTPS and data protection.

SHA-256 file integrity verification.

Security log analysis.

4. Test Plan

Test ID

Assessment Area

Test Description

Expected Secure Result

T01

Network Security

Review network segmentation

Unauthorised traffic restricted

T02

Firewall

Review permitted network services

Only necessary traffic allowed

T03

Authentication

Examine password strength

Weak passwords rejected

T04

MFA

Review administrator authentication

Second factor required

T05

IDOR

Compare access to own and another student's record using authorised test accounts

Access to another student's record denied

T06

HTTPS

Review portal connection security

Valid HTTPS connection

T07

File Integrity

Compare SHA-256 digests

Modified file produces a different digest

T08

Log Analysis

Examine repeated login failures

Suspicious activity identified and investigated

5. Evidence Collection

Evidence will be recorded using:

Simulated network architecture diagrams.

Test case results.

Screenshots from browser-based tools.

Sample security logs.

SHA-256 digest comparisons.

Documented observations.

Each evidence item will have a unique reference ID.

6. Risk Assessment

Each finding will be assessed using:

Risk Score = Likelihood × Impact

Both likelihood and impact will be evaluated on a scale of 1 to 5.

The assessment will classify findings as:

Low

Medium

High

Critical

7. Assessment Limitations

This is an educational assessment using simulated scenarios, browser-based resources and official documentation.

No unauthorised penetration testing, scanning or access to production systems is performed.

8. Expected Deliverables

Network architecture documentation.

Cybersecurity assessment methodology.

Security test plan.

Evidence register.

Risk assessment matrix.

Security findings.

Mitigation recommendations.

Final technical report.

9. Conclusion

A structured assessment methodology provides a repeatable approach to identifying security weaknesses, evaluating risks and recommending appropriate security controls in telecom and IT infrastructure environments.
