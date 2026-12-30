# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group has a hiring problem. The business expanded fast and they did not have time to put the proper systems in place for their identity life cycles. Users were provisioned manually with no naming convention, no OU structure, and Inconsistent group memberships, creating HIPAA compliance exposure for a 200+ employee healthcare organization.

•	New employees are being added manually= slow error prone and insecure
•	Departments are NOT clearly labeled or organized= no oversight or standardization
•	Access assignments are inconsistent= excess access and policy gaps
•	Accounts are overprivileged= high risk of misuse and breaches

## Solution Overview
Proposal:
Rebuild a basic employee life cycle pipeline using active directory as the identity structure for NorthStar Medical Group.

Result:
I Built NMG.com domain on Windows Server, designed a department-based OU structure for four business units, implemented RBAC using security groups mapped to each department, and provisioned 15 users with standardized naming conventions and attribute consistency. I provisioned 15 user accounts with consistent SAMAccountName and UPN formatting across four departments. Then I diagnosed and resolved a multi-cause identity incident involving incorrect OU placement and missing security group membership.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* RBAC
* GitHub

## Project Outline
* Part 1: Domain creation and domain controller promotion
* Part 2: Organizational unit and security group design
* Part 3: User provisioning and RBAC implementation
* Part 4: Incident response and resolution (NMG-0047)
* Part 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Designed department based OU structure
* Implemented RBAC with security groups mapped to each department
* Provisioned 15 user accounts with consistent naming conventions and attribute standards
* Diagnosed and resolved a multi-cause access issue (wrong OU + missing group membership)
* Documented full incident resolution with root cause analysis
