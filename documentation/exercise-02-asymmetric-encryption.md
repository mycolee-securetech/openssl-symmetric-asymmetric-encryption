# Exercise 2: Asymmetric Encryption Using RSA-2048

**Project:** Symmetric and Asymmetric Encryption Using OpenSSL

**Author:** Mycolee SecureTech

**Category:** Cybersecurity | Cryptography | Data Protection

**Environment:** Kali Linux

**Tool:** OpenSSL 3.6.2

---

## 1. Introduction

Asymmetric encryption is a cryptographic method that uses two mathematically related keys: a public key and a private key.

Unlike symmetric encryption, which uses the same secret key for encryption and decryption, asymmetric encryption uses different keys for these operations.

In this exercise, I demonstrated RSA-2048 encryption using OpenSSL. I generated a private key, extracted its matching public key, encrypted a test message using the public key, and decrypted it using the private key.

I also performed integrity verification using file comparison and SHA-256 hashing.

## 2. Objectives

- Understand asymmetric encryption.
- Understand the RSA algorithm.
- Generate an RSA-2048 private key.
- Extract the corresponding public key.
- Encrypt a message using the public key.
- Decrypt the message using the private key.
- Verify the recovered message using `cmp` and SHA-256.
- Understand the importance of private-key protection.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Practical testing environment |
| OpenSSL 3.6.2 | RSA key generation and encryption |
| Linux Terminal | Executing cryptographic commands |
| GitHub | Project documentation and evidence |

## 4. Concept Explanation

### 4.1 What is Asymmetric Encryption?

Asymmetric encryption uses a pair of cryptographic keys:

- **Public key:** Can be shared and is used to encrypt information.
- **Private key:** Must remain secret and is used to decrypt information.

Information encrypted with the public key can be decrypted using its corresponding private key.

### 4.2 What is RSA?

RSA stands for Rivest-Shamir-Adleman. It is a widely known public-key cryptographic algorithm.

RSA can be used for encryption and digital signatures.

For this practical exercise, I used RSA with a 2048-bit key.

### 4.3 What is RSA-2048?

RSA-2048 refers to an RSA key with a size of 2048 bits.

It is commonly used for public-key cryptographic operations.

### 4.4 What is OAEP?

OAEP stands for Optimal Asymmetric Encryption Padding.

It is a padding scheme used with RSA encryption. It improves the security of RSA encryption by introducing randomized padding.

In this exercise, OAEP was configured to use SHA-256.

## 5. Practical Implementation

### Step 1: Generate an RSA-2048 Private Key

Command:

```bash
openssl genpkey -algorithm RSA -out /tmp/rsa-private.pem -pkeyopt rsa_keygen_bits:2048
```

**Observation:** OpenSSL successfully generated the RSA-2048 private key.

The key was temporarily stored at:

`/tmp/rsa-private.pem`

The private key was kept out of the GitHub repository to protect sensitive cryptographic material.

### Step 2: Generate the Public Key

Command:

```bash
openssl pkey -in /tmp/rsa-private.pem -pubout -out /tmp/rsa-public.pem
```

**Observation:** OpenSSL successfully extracted the public key from the private key.

The public key was saved as:

`/tmp/rsa-public.pem`

### Step 3: Verify the Key Files

Command:

```bash
ls -lh /tmp/rsa-private.pem /tmp/rsa-public.pem
```

Results:

| Key file | Size | Permissions |
|---|---:|---|
| `rsa-private.pem` | 1.7 KB | `rw-------` |
| `rsa-public.pem` | 451 bytes | `rw-rw-r--` |

**Observation:** Both key files were successfully generated. The private key had restricted permissions, while the public key was readable by other users.

### Step 4: Create the Original Plaintext Message

Command:

```bash
echo "RSA Asymmetric Encryption is powerful" > /tmp/rsa-message.txt
```

Display the message:

```bash
cat /tmp/rsa-message.txt
```

Output:

```text
RSA Asymmetric Encryption is powerful
```

**Observation:** The original plaintext message was successfully created and displayed.

**Screenshot Evidence — Original Plaintext**

![RSA Original Plaintext](../screenshots/rsa-original-plaintext.png)

### Step 5: Encrypt the Message Using the Public Key

Command:

```bash
openssl pkeyutl -encrypt -pubin -inkey /tmp/rsa-public.pem -in /tmp/rsa-message.txt -out /tmp/rsa-encrypted.bin -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256
```

**Explanation of the command:**

| Option | Meaning |
|---|---|
| `pkeyutl` | Performs public-key cryptographic operations |
| `-encrypt` | Encrypts the input message |
| `-pubin` | Specifies that the input key is a public key |
| `-inkey` | Specifies the public-key file |
| `-in` | Specifies the original plaintext file |
| `-out` | Specifies the encrypted output file |
| `rsa_padding_mode:oaep` | Uses OAEP padding |
| `rsa_oaep_md:sha256` | Uses SHA-256 with OAEP |

**Observation:** The encryption command completed successfully without errors. The encrypted output was saved as `/tmp/rsa-encrypted.bin`.

**Screenshot Evidence — RSA Public-Key Encryption**

![RSA Public Key Encryption](../screenshots/rsa-public-key-encryption.png)

### Step 6: Verify the Encrypted File

First, inspect the encrypted file:

```bash
file /tmp/rsa-encrypted.bin
```

The command returned:

```text
/tmp/rsa-encrypted.bin: OpenPGP Public Key
```

This is a file-type identification guess based on the binary contents. It does not mean OpenPGP was used. The encryption operation was performed using RSA through OpenSSL.

Next, check the encrypted file size:

```bash
ls -lh /tmp/rsa-encrypted.bin
```

Output:

```text
-rw-rw-r-- 1 abayomi abayomi 256 Dec 18 15:44 /tmp/rsa-encrypted.bin
```

**Observation:** The encrypted file was successfully created with a size of 256 bytes.

A 2048-bit RSA key produces a 256-byte RSA ciphertext.

**Screenshot Evidence — Encrypted File Verification**

![RSA Encrypted File Verification](../screenshots/rsa-encrypted-file-verification.png)

### Step 7: Decrypt the Encrypted Message Using the Private Key

Command:

```bash
openssl pkeyutl -decrypt -inkey /tmp/rsa-private.pem -in /tmp/rsa-encrypted.bin -out /tmp/rsa-decrypted.txt -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256
```

**Explanation:**

- `-decrypt` instructs OpenSSL to decrypt the encrypted data.
- `-inkey` specifies the RSA private key.
- `-in` specifies the encrypted file.
- `-out` specifies where the recovered message will be saved.
- OAEP padding and SHA-256 are configured to match the encryption operation.

Display the decrypted message:

```bash
cat /tmp/rsa-decrypted.txt
```

Recovered output:

```text
RSA Asymmetric Encryption is powerful
```

**Observation:** The private key successfully decrypted the ciphertext and recovered the original message.

**Screenshot Evidence — RSA Private-Key Decryption**

![RSA Private Key Decryption](../screenshots/rsa-private-key-decryption.png)

### Step 8: Perform Final Integrity Verification

First, compare the original and decrypted files:

```bash
cmp /tmp/rsa-message.txt /tmp/rsa-decrypted.txt
```

**Result:** The command returned no output, confirming that both files were identical.

Next, calculate their SHA-256 hashes:

```bash
sha256sum /tmp/rsa-message.txt /tmp/rsa-decrypted.txt
```

Results:

```text
3114730de7ae2726fad47e693941b2ef4a70e5492832f56c8dfaded849e89007  /tmp/rsa-message.txt

3114730de7ae2726fad47e693941b2ef4a70e5492832f56c8dfaded849e89007  /tmp/rsa-decrypted.txt
```

**Observation:** Both files produced exactly the same SHA-256 hash. This confirmed that the decrypted message was byte-for-byte identical to the original plaintext.

**Screenshot Evidence — Final Verification**

![RSA Final Verification](../screenshots/rsa-final-verification.png)

## 6. Security Observations

1. Asymmetric encryption uses a public and private key pair.
2. The public key can be shared, but the private key must remain confidential.
3. RSA-2048 was used for this practical demonstration.
4. OAEP padding with SHA-256 was used for RSA encryption.
5. The same OAEP and SHA-256 settings were used during decryption.
6. RSA encryption is suitable for small amounts of data because RSA has message-size limitations.
7. In practical systems, RSA is commonly used to protect or establish symmetric encryption keys, while symmetric encryption handles larger amounts of data.
8. Private keys should be stored securely and protected from unauthorized access.

## 7. Conclusion

This exercise successfully demonstrated asymmetric encryption using RSA-2048 and OpenSSL.

A private key was generated, and its corresponding public key was extracted. The public key was used to encrypt a plaintext message using OAEP padding with SHA-256. The private key was then used to decrypt the encrypted message.

The `cmp` command confirmed that the original and decrypted files were identical, while the matching SHA-256 hashes provided additional verification.

This practical exercise improved my understanding of RSA encryption, public and private key relationships, OAEP padding, and secure private-key management.

**Exercise Status: Completed.**
