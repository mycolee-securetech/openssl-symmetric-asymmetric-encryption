# Symmetric and Asymmetric Encryption Using OpenSSL

**Author:** Mycolee SecureTech

**Project Category:** Cybersecurity | Cryptography | Data Protection

**Difficulty Level:** Beginner

## 1. Project Overview

This project demonstrates the practical implementation of symmetric and asymmetric encryption using OpenSSL in Kali Linux.

The project focuses on understanding how encryption protects information, how secret keys and public/private key pairs work, and why both encryption methods are important in modern cybersecurity.

It also introduces the relationship between cryptography and secure network communication through HTTPS and TLS.

## 2. Project Objectives

- Understand the principles of symmetric encryption.
- Perform AES-256-CBC encryption and decryption using OpenSSL.
- Understand public and private keys.
- Generate an RSA-2048 key pair.
- Perform RSA public-key encryption and private-key decryption.
- Understand how symmetric and asymmetric cryptography contribute to secure communication.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Practical testing environment |
| OpenSSL | Cryptographic operations |
| Wireshark | Network traffic analysis |
| GitHub | Project documentation and version control |

## 4. Project Exercises

### Exercise 1: Symmetric Encryption Using AES-256-CBC

Demonstrates how to encrypt and decrypt a file using AES-256-CBC with OpenSSL.

Key concepts:
- Symmetric encryption.
- AES-256-CBC.
- Password-based key derivation.
- Salt and encryption passwords.
- File comparison and SHA-256 verification.

### Exercise 2: Asymmetric Encryption Using RSA-2048

Demonstrates how to generate an RSA key pair and use public-key encryption and private-key decryption.

Key concepts:
- Asymmetric encryption.
- RSA-2048.
- Public keys.
- Private keys.
- Key distribution.

### Exercise 3: Understanding Encryption in Network Communication

Introduces how cryptographic methods support secure network communication.

Key concepts:
- HTTP and HTTPS.
- TLS.
- Symmetric encryption in secure communication.
- Asymmetric cryptography and key establishment.
- Wireshark traffic analysis.

## 5. Expected Learning Outcomes

At the end of this project, I aim to understand:

- The difference between symmetric and asymmetric encryption.
- How AES protects information using a shared secret key.
- How RSA uses public and private keys.
- Why symmetric encryption is commonly used for bulk data encryption.
- How cryptographic mechanisms support HTTPS and TLS communication.

## 6. Security Considerations

- Encryption passwords and private keys must remain confidential.
- Strong passwords should be used with password-based encryption.
- Encryption alone does not guarantee data integrity or authenticity.
- Secure key management is essential.
- Private keys should never be uploaded to public repositories.

## 7. Repository Structure

```text
openssl-symmetric-asymmetric-encryption/
│
├── README.md
│
├── documentation/
│   ├── exercise-01-symmetric-encryption.md
│   ├── exercise-02-asymmetric-encryption.md
│   ├── exercise-03-encryption-in-network-communication.md
│   └── final-project-report.md
│
└── screenshots/
    └── .gitkeep
```

## 8. Conclusion

This project provides practical experience with fundamental cryptographic techniques using OpenSSL.

By implementing symmetric and asymmetric encryption and examining their roles in secure communication, the project builds a foundation for understanding digital certificates and Public Key Infrastructure (PKI).
