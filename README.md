# Azure Storage Account Management

**AZ-104 Azure Administrator | Portfolio Project #4**

📄 [Read the Full Project Case Study](CASE_STUDY.md)

**Author:** Rollin Francois  
**Platform:** Microsoft Azure  
**Training:** QA AZ-104 Hands-on Lab  
**Completed:** December 2026

## Project Overview

This project demonstrates the provisioning, configuration, and security management of an Azure Storage account.

The objective was to gain practical experience administering Azure Storage while implementing geographic redundancy, authentication controls, shared access signatures, and network access restrictions.

## Technologies Used

- Microsoft Azure
- Azure Storage Accounts
- Azure Blob Storage
- Geo-Redundant Storage (GRS)
- Storage Account Access Keys
- Shared Access Signatures (SAS)
- Azure Storage Firewall
- Azure Portal

## Azure Environment

| Configuration | Value |
|---|---|
| Storage Account | calabstorage2027 |
| Resource Group | cal-3197-05b |
| Subscription | CloudAcademyLabs Prod 1 |
| Primary Region | South Central US |
| Secondary Region | North Central US |
| Account Type | StorageV2 |
| Performance | Standard |
| Replication | GRS |
| Encryption | Microsoft-managed keys |
| Minimum TLS Version | 1.2 |

*Resources were deployed within a temporary QA training environment.*

## Implementation

### 1. Storage Account Provisioning

Provisioned an Azure StorageV2 account using Standard performance and geo-redundant replication.

GRS provides:

- Three synchronous copies within the primary region.
- Asynchronous replication to a secondary region.
- Additional protection against regional infrastructure failures.

**Validation:** Azure confirmed successful provisioning, and both QA deployment validation checks passed.

### 2. Storage Account Access Keys

Completed the lab exercise covering storage account access keys and key rotation.

Key concepts included:

- Two interchangeable account access keys.
- Regeneration of access keys.
- Maintaining application connectivity during planned key rotation.
- Protecting account keys from unauthorized disclosure.

For production environments, Microsoft Entra-based authorization is preferred where supported.

### 3. Shared Access Signatures

Generated a Shared Access Signature to demonstrate delegated access to Azure Storage.

The lab configuration focused on:

- Blob service access.
- Read and List permissions.
- Time-limited authorization.
- HTTPS-only access.
- Account-key-based SAS signing.

SAS tokens provide controlled access without distributing the underlying storage account key.

### 4. Network Security

Completed the Azure Storage networking exercise.

The project explored:

- Public network access.
- Storage account firewall configurations.
- Virtual network restrictions.
- IP-based access controls.
- Private endpoint concepts.

The initial deployment permitted public network access from all networks. Authentication was still required for protected resources.

Production deployments should restrict network exposure according to application requirements.

## Validation Results

| Validation | Result |
|---|---|
| Storage account provisioning | Passed |
| Geo-redundant replication | Passed |
| QA deployment checks | 2/2 passed |
| Access key exercise | Completed |
| SAS generation | Confirmed |
| Network access exercise | Completed |

The project confirms successful storage account deployment and completion of the lab exercises. Regional failover testing was outside the verified scope.

## Security Considerations

Several security practices were reinforced:

1. Avoid exposing storage account access keys.
2. Prefer Microsoft Entra authentication where supported.
3. Use short-lived SAS tokens with minimum required permissions.
4. Restrict storage account network access.
5. Enforce HTTPS and modern TLS.
6. Rotate credentials using a planned process.
7. Never publish SAS tokens or connection strings in source repositories.

## Skills Demonstrated

- Azure Storage administration
- Storage account provisioning
- Geographic redundancy configuration
- Access key management
- SAS authentication
- Network access management
- Azure security fundamentals
- Configuration validation

## Project Outcome

Successfully completed the Managing Azure Storage Accounts hands-on lab, demonstrating foundational Azure administration skills relevant to the Microsoft AZ-104 certification.

This project reinforces practical experience securing, configuring, and managing cloud storage infrastructure.
