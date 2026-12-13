Network Architecture and Security Assessment



1. Overview

This document describes the logical network architecture of a simulated enterprise environment containing student users, administration systems, application servers and database infrastructure.

2. Network Components

Component

Purpose

Student PC

Accesses the student portal

Administration PCs

Manage student information

Network Switch

Connects internal devices

Router

Provides routing and gateway services

Firewall

Enforces network security policies

Web Server

Hosts the student portal

Database Server

Stores student records

3. Network Segmentation

The proposed environment uses separate logical network zones:

Student network

Administration network

Application server zone

Protected database zone

Segmentation helps restrict unauthorised communication between different systems.

4. Security Controls

Firewall rules restrict unnecessary network traffic.

Administration access requires authentication and MFA.

Database access is restricted to authorised application services.

HTTPS protects data in transit.

Network logs support security monitoring.

Unnecessary services and ports should be disabled.

5. Security Assessment Areas

Unauthorised network access

Weak administrator authentication

Insufficient network segmentation

Exposed services

Unprotected data transmission

Unauthorised database access

6. Assessment Limitation

This is a simulated logical architecture for educational assessment. It does not represent a live production network.
<img width="1474" height="1392" alt="image" src="https://github.com/user-attachments/assets/97dc4b57-f50b-4f44-a823-e29b260d1f28" />
