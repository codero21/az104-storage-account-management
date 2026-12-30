# Azure Portfolio Project #4
## Managing Azure Storage Accounts

**Author:** Rollin Francois  
**Platform:** Microsoft Azure  
**Certification Track:** AZ-104 Microsoft Azure Administrator  
**Training Provider:** QA (Cloud Academy)  
**Completed:** December 2026

---

## 1. Business Scenario

Organizations require cloud storage solutions that provide high availability, secure authentication, controlled access, and protection against infrastructure failures.

Azure Storage offers configurable redundancy, encryption, identity-based access controls, shared access signatures, and network security features.

This project demonstrates how an Azure administrator can deploy and manage a storage account while balancing accessibility, security, and availability.

## 2. Project Objectives

The primary objectives were to:

1. Deploy and configure an Azure Storage account.
2. Implement geo-redundant storage for regional disaster recovery.
3. Manage storage account access keys and practice key rotation.
4. Generate a Shared Access Signature (SAS) with restricted permissions.
5. Explore storage account networking and firewall controls.
6. Validate the deployed infrastructure.

## 3. Azure Environment

The project was implemented in a temporary QA-provided Azure lab environment.

| Component | Configuration |
|---|---|
| Cloud Platform | Microsoft Azure |
| Subscription | CloudAcademyLabs Prod 1 |
| Resource Group | cal-3197-05b |
| Storage Account | calabstorage2027 |
| Account Type | StorageV2 |
| Performance | Standard |
| Primary Region | South Central US |
| Secondary Region | North Central US |
| Replication | Geo-redundant storage (GRS) |
| Access Tier | Hot |
| Encryption | Microsoft-managed keys |
| Minimum TLS Version | 1.2 |
| Secure Transfer | Enabled |
| Anonymous Blob Access | Disabled |
| Blob Soft Delete | Enabled, 7 days |
| Container Soft Delete | Enabled, 7 days |

## 4. Implementation

### Phase 1: Storage Account Deployment

Created an Azure StorageV2 account using Standard performance and geo-redundant storage.

GRS provides:

- Three synchronous copies of data within the primary Azure region.
- Asynchronous replication to a geographically separate secondary region.
- Additional resilience against regional infrastructure failures.

The storage account was deployed in South Central US, with North Central US configured as the secondary replication region.

**Result:** Azure confirmed successful provisioning.

### Phase 2: Storage Access Key Management

Completed the lab exercise covering storage account access keys.

Azure Storage provides two account access keys, allowing administrators to rotate credentials while maintaining application connectivity through the alternate key.

Key concepts included:

- Storage account key authentication.
- Connection strings.
- Access key regeneration.
- Credential rotation.
- Minimizing service disruption during key rotation.

**Security consideration:** Storage account keys provide broad access privileges and must be protected.

Microsoft Entra-based authentication is generally preferable where supported.

### Phase 3: Shared Access Signature Configuration

Generated a Shared Access Signature to demonstrate temporary, delegated access to Azure Storage.

The lab configuration focused on:

| SAS Setting | Configuration |
|---|---|
| Storage Service | Blob |
| Resource Types | Service, Container, Object |
| Permissions | Read, List |
| Signing Key | key1 |
| Allowed Protocol | HTTPS |
| Expiration | Time-limited |
| IP Restrictions | Not specified |

The SAS demonstrated how applications and users can receive restricted access without obtaining the underlying storage account key.

**Security consideration:** SAS tokens should be treated as credentials and must not be exposed in public repositories.

### Phase 4: Storage Network Security

Completed the lab exercise covering Azure Storage networking and firewall configuration.

The exercise explored:

- Public network access.
- Storage firewall restrictions.
- Virtual network access controls.
- Public IP-based access restrictions.
- Private endpoint concepts.

The initial storage account deployment allowed public network access from all networks.

In production environments, network access should be restricted according to application and organizational security requirements.

The final firewall configuration was not independently captured in the available project evidence.

## 5. Validation and Testing

The storage account deployment was verified using Azure Portal and QA lab validation checks.

| Validation | Result |
|---|---|
| Storage account created | Passed |
| Storage account provisioning | Succeeded |
| Geo-redundant replication configured | Passed |
| QA deployment validations | 2 of 2 passed |
| Access key management exercise | Completed |
| SAS generation | Confirmed |
| Network security exercise | Completed |

The Azure Portal confirmed:

- Storage account: calabstorage2027
- Replication: GRS
- Primary region: South Central US
- Secondary region: North Central US
- Provisioning state: Succeeded

**Validation limitation:** Regional failover, SAS read/write behavior, and final firewall restrictions were not independently verified through captured test results.

## 6. Security Best Practices

This project reinforced several important Azure Storage security practices.

**Authentication**
- Prefer Microsoft Entra ID authorization where supported.
- Protect account keys and connection strings.
- Rotate credentials using a planned process.

**Shared Access Signatures**
- Grant minimum required permissions.
- Configure appropriate expiration periods.
- Restrict access by IP address when practical.
- Enforce HTTPS.

**Networking**
- Restrict public network access where possible.
- Use storage firewall rules to limit connectivity.
- Consider private endpoints for sensitive workloads.

**Data Protection**
- Enable appropriate redundancy.
- Use encryption at rest and in transit.
- Configure soft delete according to recovery requirements.

## 7. Challenges and Lessons Learned

### Understanding GRS and RA-GRS

During storage account creation, the Azure Portal initially displayed read-access geo-redundant storage (RA-GRS).

The configuration was corrected by disabling the secondary-region read-access option.

This reinforced the difference between GRS and RA-GRS and the importance of reviewing deployment settings before provisioning resources.

### Managing SAS Permissions

The SAS exercise demonstrated how service selection, resource types, permissions, and expiration settings determine the access granted to clients.

It also reinforced the importance of protecting SAS tokens and connection strings.

### Balancing Security and Accessibility

Storage networking configuration demonstrated that enabling public endpoints does not automatically grant anonymous access to protected storage data.

Authentication, authorization, and network access controls serve different security purposes.

## 8. Skills Demonstrated

- Azure Storage administration
- StorageV2 account provisioning
- Geo-redundant storage configuration
- Storage account access key management
- Shared Access Signature generation
- Storage network security
- Azure firewall configuration
- Encryption and data protection
- Deployment validation
- Cloud infrastructure administration

## 9. Project Outcome

Successfully completed the Managing Azure Storage Accounts hands-on lab as part of AZ-104 certification preparation.

The project demonstrated practical experience deploying Azure Storage infrastructure, configuring geographic redundancy, managing storage authentication, and exploring network security controls.

The completed exercises strengthened foundational skills applicable to Azure administration, cloud infrastructure operations, and storage security management.

---

**GitHub Portfolio:** https://github.com/codero21

**Project Repository:** https://github.com/codero21/az104-storage-account-management
