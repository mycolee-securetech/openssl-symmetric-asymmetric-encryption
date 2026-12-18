# Exercise 1: Symmetric Encryption Using AES-256-CBC

**Project:** Symmetric and Asymmetric Encryption Using OpenSSL

**Author:** Mycolee SecureTech

**Category:** Cybersecurity | Cryptography | Data Protection

**Environment:** Kali Linux

**Tool:** OpenSSL 3.6.2

---

## 1. Introduction

Symmetric encryption is a cryptographic method that uses the same secret key to encrypt and decrypt information.

In this exercise, I demonstrated symmetric encryption using OpenSSL and the AES-256-CBC algorithm.

The practical demonstration involved creating a test file, encrypting its contents, decrypting the encrypted file, and verifying that the recovered information was identical to the original.

## 2. Objectives

- Understand the concept of symmetric encryption.
- Understand AES-256-CBC.
- Encrypt a file using OpenSSL.
- Decrypt an encrypted file using the same password.
- Verify the recovered file using file comparison and SHA-256 hashing.
- Understand the importance of password strength and secure key management.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Practical testing environment |
| OpenSSL 3.6.2 | Encryption and decryption |
| Linux Terminal | Executing cryptographic commands |
| GitHub | Project documentation and evidence |

## 4. Concept Explanation

### 4.1 What is AES?

AES stands for Advanced Encryption Standard.

It is a symmetric encryption algorithm widely used to protect sensitive information.

AES supports three key sizes:

- AES-128
- AES-192
- AES-256

For this practical exercise, AES-256 was used.

### 4.2 What is CBC Mode?

CBC stands for Cipher Block Chaining.

It is an encryption mode where each plaintext block is combined with the previous ciphertext block before encryption. The first block uses an initialization vector (IV).

CBC helps prevent identical plaintext blocks from producing identical ciphertext blocks under the same encryption operation.

However, CBC does not provide authentication or independently detect unauthorized modification of encrypted data.

### 4.3 What is Salt?

A salt is a random value used with password-based key derivation. It helps protect password-based encryption against precomputed attacks.

### 4.4 What is PBKDF2?

PBKDF2 is a password-based key derivation function. It derives cryptographic key material from a password and makes password guessing more computationally expensive.

## 5. Practical Implementation

### Step 1: Verify OpenSSL Installation

Command:

```bash
openssl version
```

Output:

```text
OpenSSL 3.6.2 7 Apr 2026
```

**Observation:** OpenSSL was successfully installed and available for the practical demonstration.

### Step 2: Create a Test File

Command:

```bash
echo "Network Security is powerful" > secret.txt
```

Display the file:

```bash
cat secret.txt
```

Output:

```text
Network Security is powerful
```

**Observation:** The file contained readable information that would be protected through encryption.

### Step 3: Encrypt the File Using AES-256-CBC

Command:

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -iter 100000 -in secret.txt -out secret.enc
```

OpenSSL requested an encryption password and confirmation.

**Explanation of the command:**

| Option | Meaning |
|---|---|
| `enc` | OpenSSL encryption command |
| `-aes-256-cbc` | Specifies AES-256-CBC |
| `-salt` | Adds a random salt |
| `-pbkdf2` | Uses PBKDF2 for password-based key derivation |
| `-iter 100000` | Sets the PBKDF2 iteration count |
| `-in secret.txt` | Specifies the original file |
| `-out secret.enc` | Specifies the encrypted output file |

**Observation:** The encryption completed successfully. The encrypted output was saved as `secret.enc`.

### Step 4: Verify the Encrypted File

Command:

```bash
ls -lh secret.txt secret.enc
```

Results:

| File | Size |
|---|---:|
| `secret.txt` | 29 bytes |
| `secret.enc` | 48 bytes |

**Observation:** The encrypted file contained unreadable binary data instead of the original readable message.

The encrypted output was larger because it included encryption metadata, salt and CBC block padding.

### Step 5: Decrypt the Encrypted File

Command:

```bash
openssl enc -aes-256-cbc -d -pbkdf2 -iter 100000 -in secret.enc -out decrypted.txt
```

OpenSSL requested the decryption password. The same password used during encryption was entered.

Display the recovered file:

```bash
cat decrypted.txt
```

Recovered output:

```text
Network Security is powerful
```

**Observation:** The original message was successfully recovered.

### Step 6: Verify the Recovered File

First, compare both files:

```bash
cmp secret.txt decrypted.txt
```

**Result:** No output was returned, confirming that both files were identical.

Next, calculate their SHA-256 hashes:

```bash
sha256sum secret.txt decrypted.txt
```

Results:

```text
22a8e16b95b61dda273c8f00bad030abc507e13c7d9cc5e6edf3df9869d2fec9  secret.txt

22a8e16b95b61dda273c8f00bad030abc507e13c7d9cc5e6edf3df9869d2fec9  decrypted.txt
```

**Observation:** Both files produced exactly the same SHA-256 hash. This confirmed that the decrypted file was byte-for-byte identical to the original.

## 6. Screenshots and Evidence

The following screenshots provide visual evidence of the practical implementation. All screenshots are stored in the repository's `screenshots/` directory.

### 6.1 Original Plaintext File

This screenshot shows the creation and display of the original plaintext message.

![Original Plaintext File](../screenshots/aes-original-plaintext.png)

### 6.2 AES-256-CBC Encryption

This screenshot shows the successful encryption command using OpenSSL.

![AES-256-CBC Encryption](../screenshots/aes-encryption.png)

### 6.3 AES Decryption

This screenshot shows the decryption process and recovery of the original message.

![AES Decryption](../screenshots/aes-decryption.png)

### 6.4 Final Verification

This screenshot shows the file comparison and matching SHA-256 hashes.

![AES Final Verification](../screenshots/aes-final-verification.png)

## 7. Security Observations

1. Symmetric encryption uses the same secret key for encryption and decryption.
2. AES-256 provides strong encryption when implemented correctly.
3. Password strength matters because weak passwords can be vulnerable to guessing attacks.
4. PBKDF2 increases the computational cost of password guessing.
5. Salt helps protect against precomputed password attacks.
6. CBC mode does not provide authentication, so additional protection is needed to detect unauthorized modification of encrypted data.
7. Encryption passwords and secret keys must be protected from unauthorized access.

## 8. Conclusion

This exercise successfully demonstrated symmetric encryption using OpenSSL and AES-256-CBC.

A plaintext file containing the message "Network Security is powerful" was encrypted into unreadable ciphertext and subsequently decrypted using the same password.

The `cmp` command returned no differences, while the SHA-256 hashes of the original and decrypted files matched exactly.

This practical exercise improved my understanding of symmetric encryption, AES-256-CBC, password-based key derivation, and the importance of protecting encryption passwords.

**Exercise Status: Completed.**
