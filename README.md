# Microsoft-Entra-ID-IAM-Lab
Hands-on Microsoft Entra ID IAM lab demonstrating identity management, group-based RBAC, least privilege, application registration, Temporary Access Pass and Microsoft Authenticator MFA.

## Project Overview

This project is a hands-on Microsoft Entra ID Identity and Access Management (IAM) lab designed to demonstrate how identities, groups, authorization, application identities, and strong authentication are managed in a cloud-based enterprise environment.

The project follows a practical IAM workflow starting with user and group creation, followed by Azure RBAC and least-privilege access, application registration, and strong authentication using Temporary Access Pass (TAP) and Microsoft Authenticator.

## What This Project Demonstrates

- Microsoft Entra ID user management
- Security group creation and membership management
- Azure Role-Based Access Control (RBAC)
- Group-based authorization
- Least-privilege access
- Azure subscription-level access control
- Microsoft Entra application registration
- Authentication method management
- Temporary Access Pass (TAP)
- Microsoft Authenticator MFA registration
- Authentication vs. authorization concepts
- Security configuration and verification

---

## Lab Scenario

A test employee identity, **John Smith**, was created in Microsoft Entra ID.

The identity was added to an **IT-Developers** security group. Instead of assigning Azure permissions directly to John, the **Reader** RBAC role was assigned to the group at the subscription scope.

A sample application named **Contoso-Employee-Portal** was also registered as a single-tenant application.

Finally, a **Temporary Access Pass (TAP)** was created for John Smith to bootstrap strong authentication, after which **Microsoft Authenticator** was registered on an Android device.

