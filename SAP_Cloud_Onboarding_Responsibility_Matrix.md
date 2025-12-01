# Responsibility Matrix for SAP Cloud Solutions Onboarding

> **Scope**: MaCo-Cloud (Market Communication Cloud)
>
> This table is based on SAP Utilities onboarding projects to distinguishes SAP, Consultant Group, and Customer responsibilities.

---

## Legend

| Symbol | Responsibility |
|--------|----------------|
| **S** | SAP responsibility |
| **C** | Consultant responsibility |
| **U** | Customer responsibility |

---

## 1. Commercial & Contract Setup

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Provide commercial offers / quotes | **S** | | **U** (review & sign) |
| Create Global Account in BTP after contract | **S** | | |
| Assign purchased entitlements | **S** | | |
| Confirm purchased regions and services | **S** | **C** | **U** |

---

## 2. Preparing for the Onboarding

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Prepare the Global Account | **S** | **C** | **U** (provide requirements) |
| Check the Entitlement of the Global Account | **S** | **C** | |
| Plan the Subaccounts | | **C** | **U** (approve structure) |
| Create the Subaccounts | | **C** | |
| Prepare the User Management | | **C** | **U** (provide user list) |

---

## 3. Onboarding to the Application

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Trigger the Onboarding Dialog with SAP | **S** | **C** | **U** |
| Add the Service Plan | **S** | **C** | |
| Create the Application Plan | | **C** | **U** (approve plan) |
| Access the SAP Fiori Launchpad and Finalize the Onboarding | | **C** | **U** (validate) |

---

## 4. User and Authorization Management

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Defining Roles and Bundling Them into Role Collections | | **C** | **U** (define requirements) |
| Assigning Role Collections to Users or User Groups | | **C** | **U** (approve assignments) |
| Synchronizing Users With the Cloud ABAP Tenants | | **C** | |

---

## 5. Master Data Management

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Categories of Market Partners Explained | **S** | **C** | **U** (understand categories) |
| Managing the Data of Own Market Partners | | | **U** |
| Managing the Data of Communication Market Partners | | **C** | **U** (provide data) |
| Analyzing and Reprocessing Mass-Upload Jobs | | **C** | **U** (validate results) |
| Managing the Contacts to Be Added to EDIFACT Messages | | **C** | **U** (provide contact info) |

---

## 6. Connectivity & Integration Setup

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Adding Relevant IP Addresses to Allowlist | | **C** | **U** (approve IPs) |
| From SAP S/4HANA to SAP Market Communication for Utilities | | **C** | **U** (provide system access) |
| From SAP Market Communication for Utilities to SAP S/4HANA | | **C** | **U** (provide system access) |
| Troubleshooting SAP S/4HANA Connections | | **C** | **U** (support troubleshooting) |
| Establishing AS4 Connections | | **C** | |
| Establishing Web API Connections | | **C** | |
| Establishing AS2 Connections | | **C** | |
| Connecting Email Servers | | **C** | **U** (provide email server details) |

---


## 7. Security and Data Protection

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Security Recommendations for SAP Market Communication for Utilities | **S** | **C** | |
| Secure Data Exchange Between You and SAP | **S** | **C** | **U** (comply with requirements) |
| Data Protection and Privacy | **S** | **C** | **U** (define policies) |
| Monitoring | | **C** | **U** (review alerts) |

---

## 8. Archiving and Data Export

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Archiving Market Messages and Processes | | **C** | **U** (define retention policies) |
| Exporting Data | | **C** | **U** (request exports) |

---

## 9. Optional Setup

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Splitting and Routing of Market Messages | | **C** | **U** (define routing rules) |
| Managing Advanced Configurations | | **C** | **U** (approve configurations) |
| Migrating Processes from SAP ERP | | **C** | **U** (provide ERP data) |

---

## 10. End-to-End Testing & Cutover

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Provide system readiness information | **S** | | |
| Create test plans | | **C** | |
| Execute tests | | **C** | **U** |
| Resolve integration errors | | **C** | |
| Cutover planning | | **C** | **U** (confirm dates & data) |

---

## 11. Error Handling

| Activity | SAP | Consultant | Customer |
|----------|-----|------------|----------|
| Error Handling and Troubleshooting | **S** (provide support) | **C** | **U** (report issues) |

---

### Notes

- This responsibility matrix is designed for SAP Utilities onboarding projects involving MaCo-Cloud
- Clear delineation of responsibilities helps prevent scope gaps and ensures smooth project execution
- Consultant responsibilities typically include technical configuration and integration tasks
- Customer responsibilities focus on business decisions, data provision, and final operational ownership
- SAP responsibilities are primarily around service provisioning and platform enablement
