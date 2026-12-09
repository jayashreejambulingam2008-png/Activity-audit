# EXPERIMENT 4: Asset-Oriented Risk Assessment of Storage Assets in AWS and Azure
## Name : JAYASHREE J
## Reg No : 212225040145

## Objective

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and overall risk level.

## 1. Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:

   - Bucket name
   - AWS Region
   - Number and type of objects

**Screenshot:** S3 Bucket Overview

<img width="619" height="260" alt="image" src="https://github.com/user-attachments/assets/4352769d-1780-4e5f-809a-49204c9e8670" />


## Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Navigate to the **Permissions** tab.
3. Locate **Block public access (bucket settings)**.
4. Check the **Block all public access** setting.

### Record

| Configuration | Assessment |
|---|---|
| ON | Secure configuration against public access |
| OFF | Potential public-access risk; requires further investigation |

**Screenshot:** Block Public Access Settings

<img width="616" height="260" alt="image" src="https://github.com/user-attachments/assets/66fbffe3-9e22-406f-9de2-46abd6805674" />



## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record its current status:

   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning

<img width="615" height="260" alt="image" src="https://github.com/user-attachments/assets/dce2a747-59b9-4933-9fcd-9b926a168f35" />

## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption

<img width="615" height="264" alt="image" src="https://github.com/user-attachments/assets/f1009f63-6e2a-4a12-931b-857949218b93" />

## Step 6: Check Bucket Policy

1. Navigate to the **Permissions** tab.
2. Locate the **Bucket policy** section.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy Section

<img width="1252" height="379" alt="image" src="https://github.com/user-attachments/assets/1aa07c29-ce15-4d6a-a483-54aa6d0f9563" />


- No policy
- 
## Step 7: Check Object Ownership and ACL

1. In the **Permissions** tab, locate **Object Ownership**.
2. Record the current configuration.

### Common Secure Configuration: Bucket Owner Enforced

This configuration means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

**Screenshot:** Object Ownership

<img width="619" height="263" alt="image" src="https://github.com/user-attachments/assets/7fe73d39-3225-452f-9686-0259daf7da68" />

## Step 8: Check Server Access Logging

1. Navigate to the **Properties** tab.
2. Locate **Server access logging**.
3. Record whether it is:

   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging

<img width="1240" height="367" alt="image" src="https://github.com/user-attachments/assets/7738801e-424e-4c57-b4b7-475a5a1779f9" />


---

# PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

## 1. Risk Assessment Formula

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Score | Description |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

### Impact Scale

| Score | Description |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

## 2. Sample AWS Risk Assessment

Students must use their actual AWS S3 configuration while preparing the final risk assessment table.

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation |
|---|---|---|---:|---:|---:|---|---|
| S3 Bucket | Access logging disabled | Difficult investigation of unauthorized activity | 3 | 3 | 9 | Medium | Enable appropriate logging |
| S3 Bucket | Public access enabled* | Unauthorized data access | 4 | 5 | 20 | Critical | Enable Block Public Access |
| S3 Bucket | Weak access permissions* | Unauthorized modification/access | 3 | 4 | 12 | High | Apply least privilege |


---

## 3. Risk Assessment Summary

The AWS S3 assessment focuses on identifying configuration weaknesses that could affect the confidentiality, integrity, and availability of stored data.

The assessment examines:

- Public access restrictions
- Data versioning
- Default encryption
- Bucket access policies
- Object ownership and ACL settings
- Server access logging

Appropriate security controls should be implemented to reduce identified risks and improve the overall security posture of the storage asset.

---



## Conclusion

The experiment demonstrates how asset-oriented risk assessment can be performed on cloud storage services. By examining AWS S3 configurations and identifying potential vulnerabilities, security risks can be evaluated based on their likelihood and impact.

Implementing appropriate security controls, such as access restrictions, encryption, versioning, and logging, helps protect cloud storage assets against unauthorized access, data loss, and other security threats.
