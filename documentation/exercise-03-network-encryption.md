# Exercise 3 — Understanding Encryption in Network Communication

## 1. Introduction

This exercise demonstrates how encryption protects information during network communication. It explores the differences between HTTP and HTTPS, examines a website's TLS certificate, and uses OpenSSL to inspect and verify a secure connection.

The practical work was performed using Kali Linux and OpenSSL.

## 2. Objectives

- Establish a secure HTTPS connection using OpenSSL.
- Inspect a website's TLS certificate.
- Examine HTTP and HTTPS response headers.
- Verify the server's TLS certificate.
- Understand how symmetric and asymmetric cryptography work together in secure network communication.

## 3. Tools and Technologies

- Kali Linux
- OpenSSL 3.6.2
- cURL
- TLS 1.3
- HTTP and HTTPS

## 4. Practical Implementation

### Step 1: Establishing an HTTPS/TLS Connection

The following command was used to establish a secure connection to example.com:

```bash
openssl s_client -connect example.com:443 -servername example.com -brief < /dev/null
```

**Observed results:**

- Connection established successfully.
- Protocol version: TLS 1.3.
- Cipher suite: TLS_AES_256_GCM_SHA384.
- Certificate verification: OK.
- Negotiated group: X25519MLKEM768.

**Explanation:**

TLS (Transport Layer Security) protects information transmitted between a client and a server.

The negotiated AES-256-GCM cipher suite provides authenticated symmetric encryption for TLS application data. The negotiated X25519MLKEM768 group is used for hybrid key establishment.

**Screenshot evidence:**

![HTTPS TLS Connection](../screenshots/https-tls-connection.png)

### Step 2: Inspecting the TLS Certificate

The following command was used to inspect the server's TLS certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com < /dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

**Observed results:**

- Subject: CN=example.com
- Issuer: Cloudflare TLS Issuing ECC CA 3
- Certificate validity begins: November 24, 2026.
- Certificate expiry: February 22, 2027.

**Explanation:**

A TLS certificate helps establish the identity of a server.

- **Subject:** Identifies the domain associated with the certificate.
- **Issuer:** Identifies the certificate authority that issued it.
- **Not Before:** Indicates when the certificate becomes valid.
- **Not After:** Indicates when the certificate expires.

Certificate validation helps clients determine whether they can trust the server's presented identity.

**Screenshot evidence:**

![TLS Certificate Details](../screenshots/tls-certificate-details.png)

### Step 3: Comparing HTTP and HTTPS

#### Step 3A: HTTP Request

The following command was used to inspect the HTTP response headers:

```bash
curl -I http://example.com
```

**Observed result:**

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
```

**Explanation:**

HTTP stands for Hypertext Transfer Protocol. It does not provide TLS encryption by itself.

A normal HTTP connection does not protect the transmitted application data against interception or modification through TLS.

The `-I` option instructs cURL to request and display the response headers.

**Screenshot evidence:**

![HTTP Response Headers](../screenshots/http-response-headers.png)

#### Step 3B: HTTPS Request

The following command was used to inspect the HTTPS response headers:

```bash
curl -I https://example.com
```

**Observed result:**

```text
HTTP/2 200
content-type: text/html; charset=utf-8
server: cloudflare
```

**Explanation:**

HTTPS stands for Hypertext Transfer Protocol Secure. It is HTTP communication protected by TLS.

TLS provides:
- Confidentiality through encryption.
- Integrity protection against undetected modification.
- Authentication of the server through certificate validation.

The response headers alone do not display the encrypted application data. The security comes from the TLS connection carrying the HTTP communication.

**Screenshot evidence:**

![HTTPS Response Headers](../screenshots/https-response-headers.png)

### Step 4: Verifying the TLS Certificate

The following command was used to verify the server's TLS certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com -verify_return_error < /dev/null
```

**Observed results:**

```text
Verification: OK
Protocol: TLSv1.3
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 256 bit
Verify return code: 0 (ok)
```

**Explanation:**

The output confirmed that OpenSSL successfully verified the server's certificate chain using its configured trust store.

The most important result was:

```text
Verify return code: 0 (ok)
```

This indicates successful certificate verification.

The negotiated TLS 1.3 connection also used AES-256-GCM as its cipher suite.

**Screenshot evidence:**

![TLS Certificate Verification](../screenshots/tls-certificate-verification.png)

## 5. How Symmetric and Asymmetric Encryption Work Together in HTTPS

HTTPS uses both asymmetric and symmetric cryptographic techniques.

**Asymmetric cryptography:**
- Uses public and private keys.
- Supports authentication through digital certificates and signatures.
- TLS uses key-establishment mechanisms to establish shared session secrets.

**Symmetric cryptography:**
- Uses shared secret keys.
- Encrypts and protects application data efficiently.
- AES-256-GCM is an example of an authenticated encryption algorithm used by TLS.

During a TLS connection, the client and server establish shared session keys through the negotiated key-establishment process. Symmetric encryption then protects the application data exchanged between them.

This combination provides secure and efficient network communication.

## 6. Key Findings

1. A secure TLS 1.3 connection was successfully established.
2. The server presented a TLS certificate for example.com.
3. The certificate details and validity period were inspected.
4. HTTP and HTTPS response headers were examined and compared.
5. OpenSSL successfully verified the server's certificate chain.
6. AES-256-GCM was negotiated for the TLS connection.
7. The practical exercise demonstrated how cryptographic techniques help protect network communication.

## 7. Conclusion

This exercise demonstrated the role of encryption in securing network communication.

Using OpenSSL and cURL, I established a TLS connection, inspected a server certificate, compared HTTP and HTTPS responses, and verified the certificate chain.

The exercise also improved my understanding of how asymmetric cryptography supports authentication and key establishment while symmetric encryption protects application data.

**Project:** Symmetric and Asymmetric Encryption Using OpenSSL

**Author:** Mycolee SecureTech

**Focus:** Cybersecurity | Cryptography | OpenSSL | Network Security
