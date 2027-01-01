# Security & Architecture Overview

TestCompass is a cloud-based Model-Based Testing tool built around the Intent-Driven early Model-Based Testing (eMBT) approach. It helps teams explore intended behaviour, uncover risks and build shared understanding through visual modelling and systematic test design.

As a SaaS platform hosted on Amazon Web Services (AWS) in the European Union, TestCompass uses security and data protection measures to protect customer test models, project information and account data.

This page provides an overview of the platform's hosting, encryption, access controls, backups and operational security measures.

Below is an overview of the core security, hosting, and data protection measures implemented within the TestCompass infrastructure.

<p align="center">
  <img src="Architecture.png" alt="TestCompass Architecture & Security Overview" width="550" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);">
</p>

---

## Network Traffic & Encryption

All communication between your web browser and the TestCompass backend is secured using industry-standard encryption protocols:

- **HTTPS / TLS Enforced:** All connections are made using **HTTPS**, ensuring that network traffic is fully encrypted via **SSL/TLS (Secure Sockets Layer / Transport Layer Security)**. This helps protect data in transit against unauthorised interception or modification.

---

## Backend Infrastructure & Hosting

TestCompass is hosted on Amazon Web Services (AWS), using cloud infrastructure located in the Frankfurt region of the European Union.

- **European Data Residency:** All TestCompass infrastructure and data storage are **physically located within the European Union (EU - Frankfurt region)**.
- **VPC & Firewall Protection:** Our systems are containerized and firewalled using AWS **VPC (Virtual Private Cloud)** technology.
- **Access Control:** Access is strictly secured using AWS **IAM (Identity and Access Management)** frameworks.
- **Security Best Practices:** All backend resources are configured in strict accordance with industry security best practices and AWS security guidelines.

---

## Data Storage & Backup

Your test models, project configurations, and user account information are protected at rest and against data loss:

- **Encryption at Rest:** All TestCompass customer data is encrypted at rest using industry-standard **AES-256 encryption**.
- **Automated Backups:** Regular, secure backups are performed continuously to safeguard against data loss and ensure platform reliability.

---

## Business Continuity, Disaster Recovery & Data Disposal

TestCompass maintains operational procedures and recovery measures designed to support platform availability and responsible data lifecycle management.

### Business Continuity & High Availability
- **Multi-AZ Deployment:** Core database instances and application services are deployed across multiple Availability Zones (Multi-AZ) within AWS EU to maintain continuous uptime and automatic failover in the event of localized infrastructure issues.
- **Proactive Monitoring:** AWS CloudWatch continuously aggregates performance metrics and system alerts to detect and resolve potential issues proactively.

### Disaster Recovery
- **Recovery Objectives:** Built with a **Recovery Time Objective (RTO)** of under 1 hour for automated database failover, and a **Recovery Point Objective (RPO)** of maximum 24 hours based on daily automated backups.
- **Snapshot Retention:** Daily database backups are securely retained for a rolling 7-day period.
- **Automated Failover:** Standby instances are kept in continuous sync, allowing automatic recovery with minimal operational disruption.

### Data Disposal & Privacy (GDPR)
- **Account Purging:** When a user or workspace account is deleted, all associated test models, project configurations, and personal account data are permanently removed from active databases.
- **Backup Lifecycle:** Data existing within daily automated backups is permanently purged and overwritten in alignment with our 7-day backup retention policy.

---

## Questions or Enterprise Security Reviews?

If your organization requires a detailed security assessment, vendor risk review, or has specific compliance questions regarding TestCompass, please get in touch with us via [our website](https://www.compass-testservices.com).

If your organization requires a detailed security assessment, vendor risk review, or has specific compliance questions regarding TestCompass, please [contact us through our website](https://www.compass-testservices.com).

---

## Navigation

⬅️ **[Back to Documentation Index](index.md)**
