# CLOUD-SECURITY-IMPLEMENTATION

**COMPANY**: CODTECH IT SOLUTIONS

**NAME**: Ashutosh Watharkar

**INTERN ID**: CT04DF1778

**DOMAIN**: Cloud Computing

**DURATION**: 4 Weeks

**MENTOR**: Neela Santosh

---

## 🔐 Task 4 – AWS Cloud Security: IAM Policies, Secure Storage & Encryption

### 📌 Objective

Implement **IAM policies**, configure **secure S3 storage**, and enable **data encryption** on AWS to ensure **restricted access** and **data protection**.

---

## 🔧 Steps Performed

1. **Created IAM Policy (JSON)**

   * Allowed only `GetObject` and `PutObject` for specific S3 bucket.
   * Attached to role `S3LimitedAccessRole`.

2. **Created IAM Role & Attached Policy**

   * Role applied to EC2/Lambda for restricted access.
   * Verified permissions using test access.

3. **Configured Secure S3 Storage**

   * Enabled **default server-side encryption (SSE-S3)**.
   * Verified via object metadata.

4. **Enabled Bucket Versioning**

   * Multiple versions retained for rollback protection.

5. **Tested Permissions**

   * Unauthorized users blocked.
   * Allowed access for authorized IAM role.

---

## 📎 Deliverables

✔️ IAM Policy JSON + Screenshot of IAM Role
✔️ S3 bucket screenshot with SSE-S3 + versioning enabled
✔️ Metadata showing encryption enabled (`AES256`)
✔️ Access verification test

---

## 📚 Real-World Use Cases

* **Enterprise Data Access Control** (restricted teams)
* **Encryption Compliance** (HIPAA, PCI-DSS, GDPR)
* **Secure App Integration** (Lambda/EC2 with scoped permissions)
* **Audit & Logging** with CloudTrail + S3 Versioning

---

## 🔐 Security Best Practices

* ✅ **Least Privilege Access**
* ✅ **Encryption at Rest (SSE-S3)**
* ✅ **Block Public Access**
* ✅ **Policy Testing via CLI & Console**

---

## 💡 Skills Gained

* IAM policy creation & role assignment
* Configuring secure S3 storage & metadata validation
* Cloud security principles in real-world design
* Applying DevSecOps mindset in AWS

---

## ✅ Conclusion

This task gave **hands-on AWS security experience** by implementing IAM policies, encryption, and least-privilege design. These are critical for enterprise-grade security, compliance, and cloud-native applications.

---
Output -<img width="1536" height="1024" alt="CLOUD-SECURITY-IMPLEMENTATION" src="https://github.com/user-attachments/assets/0ea89573-3b02-45e3-8379-2ac49d2d5604" />

