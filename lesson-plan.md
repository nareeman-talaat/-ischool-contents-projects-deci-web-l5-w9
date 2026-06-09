# DECI Cybersecurity Program
## Lesson Plan — Advanced Cryptography for System Protection

**Session:** Advanced Track · Cryptography Deep Dive  
**Duration:** 60–75 Minutes  
**Format:** Video-Recorded Instructional Session  
**Instructor Level:** Advanced / Subject Matter Expert  

---

## 🎯 Learning Objectives

By the end of this session, learners will be able to:

| # | Objective | Bloom's Level |
|---|-----------|---------------|
| 1 | **Define** cryptography and distinguish between symmetric and asymmetric encryption systems | Remember / Understand |
| 2 | **Identify** and explain real-world applications of encryption in HTTPS, messaging apps, and device security | Understand / Apply |
| 3 | **Describe** how hash functions work, including the avalanche effect, collision resistance, and common use cases such as password storage and blockchain | Understand |
| 4 | **Explain** the mechanism of digital signatures — how messages are signed, transmitted, and verified — and articulate the role of non-repudiation | Analyze |
| 5 | **Trace** the steps of a TLS 1.3 handshake and explain how it achieves confidentiality, integrity, and authentication simultaneously | Analyze |
| 6 | **Evaluate** a digital certificate's trust chain from Root CA to end-entity and assess what happens when the chain of trust is compromised | Evaluate |
| 7 | **Apply** cryptographic principles to design a secure system architecture (e.g., messaging app) using the correct combination of techniques | Create |

---

## 📋 Session Outline with Timing

### Topic 1 — What Is Cryptography? (Recap & Reframing) · ⏱ 8 min

**Learning Goal:** Re-anchor cryptography as a practical, layered system — not just "scrambling data."

**Content Coverage:**
- Etymology and core definition: the science of secure communication
- The CIA Triad in cryptographic terms:
  - **Confidentiality** → Encryption (symmetric & asymmetric)
  - **Integrity** → Hashing (SHA-256, BLAKE3)
  - **Authenticity** → Digital Signatures
- Symmetric encryption: One key, both encrypt & decrypt (AES-256, ChaCha20)
- Asymmetric encryption: Public + Private key pair (RSA, ECC, Diffie-Hellman)
- Key vocabulary: plaintext, ciphertext, key, algorithm, cipher suite

**Real-World Hook:** Ask learners — "Has anyone opened WhatsApp or used online banking today? That's cryptography in action, right now."

**Teaching Approach:** Conceptual framing with the letter analogy:
- Envelope seal = encryption (confidentiality)
- Wax stamp = hashing (integrity)
- Notary mark = digital signature (authenticity)

**Checkpoint:** Quick verbal check — "What's the difference between why you'd use symmetric vs asymmetric encryption?"

---

### Topic 2 — Real-Life Encryption in Action · ⏱ 8 min

**Learning Goal:** Ground cryptographic theory in three concrete, familiar scenarios.

**Scenario 1 — HTTPS:**
- HTTP vs HTTPS: what changes, what the padlock means
- TLS encrypts everything: headers, URLs, cookies, form data
- Real fact: 95%+ of web traffic is now HTTPS
- Analogy: Postcard (HTTP) vs sealed armored courier (HTTPS)

**Scenario 2 — WhatsApp End-to-End Encryption:**
- Signal Protocol: asymmetric key exchange + symmetric message encryption
- What "end-to-end" means vs server-side encryption
- Perfect forward secrecy: each conversation has unique, rotating keys
- Discussion trigger: FBI vs Apple debate

**Scenario 3 — Device Encryption:**
- BitLocker (Windows), FileVault (macOS), iOS Secure Enclave, Android FBE
- AES-256 full-disk encryption — PIN-derived key derivation (PBKDF2)
- FBI vs Apple 2016 — landmark encryption integrity case

**Activity:** "Look at your phone settings right now — is device encryption enabled?"

---

### Topic 3 — What Is a Hash Function? · ⏱ 7 min

**Learning Goal:** Build a precise mental model of hash functions.

**Content Coverage:**
- Definition: fixed-size output from any input, one-way function
- Five critical properties:
  1. Deterministic
  2. One-way (pre-image resistant)
  3. Avalanche effect
  4. Fixed output size (SHA-256 = 64 hex chars)
  5. Collision resistant
- Algorithm landscape: MD5 ❌ → SHA-1 ❌ → SHA-256 ✅ → SHA-3 ✅ → BLAKE3 ✅
- Use Cases: Password storage (Argon2/bcrypt), file integrity, blockchain, Git

**🖥 LIVE DEMO:** emn178.github.io/online-tools/sha256.html  
Hash "DECI" → change to "deci" → observe complete output change.

**Activity (Slide 25):** Hash Explorer — learners hash their own name, add a space, observe change.

**Checkpoint:** "If two users have the same password, what happens to their stored hashes?" → Leads to salting.

---

### Topic 4 — Digital Signatures: Proving It's Really You · ⏱ 7 min

**Learning Goal:** Understand signatures as the mechanism for authenticity and non-repudiation.

**Signing Process (5 Steps):**
1. Hash the message (SHA-256)
2. Encrypt hash with signer's PRIVATE key → signature created
3. Attach signature to message, transmit
4. Receiver decrypts signature using signer's PUBLIC key → recovers hash
5. Receiver hashes received message → compares → if match: authentic & unmodified

**Non-Repudiation:** Only the private key holder could have signed it. Cannot deny.

**Real-World Uses:** Code signing, DocuSign, PGP email, cryptocurrency transactions, software updates.

**Case Study — SolarWinds 2020:**  
Attackers stole SolarWinds' code signing cert → signed malware as legitimate updates → 18,000+ organizations infected including US Treasury and CISA.

**Hands-On:** Right-click any .exe → Properties → Digital Signatures tab.

---

### Topic 5 — HTTPS and the Browser Padlock · ⏱ 8 min

**Learning Goal:** Understand TLS 1.3 as the synthesis of all cryptographic elements.

**TLS 1.3 Handshake (6 Steps):**
1. Client Hello — supported cipher suites, TLS version
2. Server Hello — server selects cipher, sends certificate
3. Certificate Verification — client validates cert against CA chain
4. Key Exchange — Diffie-Hellman ephemeral (no secret over wire)
5. Session Key Derivation — both sides independently compute same session key
6. Encrypted Communication — AES encryption + HMAC-SHA256 integrity

**Key Concepts:** Perfect Forward Secrecy, cipher suite anatomy, 1-RTT vs 2-RTT.

**🖥 LIVE DEMO:** Chrome → google.com → Padlock → Certificate → DevTools Security tab  
Also: neverssl.com (HTTP) + ssllabs.com/ssltest

---

### Topic 6 — Digital Certificates and Trust Chains · ⏱ 8 min

**Learning Goal:** Understand PKI infrastructure and how browser trust is established.

**Content Coverage:**
- X.509 certificate structure: Subject, Issuer, Public Key, Validity, CA Signature
- Certificate types: DV, OV, EV
- Let's Encrypt — free automated DV certs for 300M+ websites
- The 3-Level Trust Chain: Root CA → Intermediate CA → End-Entity Cert
- Browser trust store: ~170 pre-installed Root CAs
- Certificate Transparency: Google's public cert log mandate (crt.sh)

**Case Study — DigiNotar 2011:**  
Dutch CA breached → fraudulent certs for google.com → 300,000 Iranian users intercepted via MITM → browsers revoked trust → company bankrupt within weeks → led to Certificate Transparency initiative.

**🖥 Activity:** Inspect google.com cert chain in Chrome + search crt.sh.

---

## 🛠 Tools & Resources

| Category | Tool | Purpose |
|----------|------|---------|
| 🔢 Hashing | emn178.github.io/online-tools/sha256.html | Live SHA-256 demo |
| 🔢 Password Hashes | crackstation.net | Rainbow table attack demo |
| 🔒 SSL Analysis | ssllabs.com/ssltest | TLS quality analysis |
| 🏛️ Cert Transparency | crt.sh | Certificate log search |
| 🌐 HTTP Demo | neverssl.com | Unencrypted HTTP reference |
| 🔬 Dev Tools | Chrome DevTools → Security Tab | Live TLS inspection |
| 📚 Reference | cloudflare.com/learning | Security learning center |
| 📚 Standards | csrc.nist.gov | NIST cryptographic standards |

---

## 🏋️ Hands-On Activities

### Activity 1: Hash Function Explorer (Topic 3 · 4 min)
- Hash your name → add a space → hash empty string → try to find a collision
- **Learning:** Avalanche effect, one-way property, fixed output

### Activity 2: Certificate Chain Investigation (Topic 6 · 5 min)
- Inspect google.com cert chain in Chrome + search crt.sh
- **Learning:** Real cert structure, trust chain, CA hierarchy

### Activity 3: Design a Secure Messaging App (Closing · 5 min)
- Apply CIA Triad to architect a messaging system
- **Learning:** Synthesis — applying all 6 topics in a design context

---

## 📊 Expected Learning Outcomes

After this session, learners will:

1. ✅ Explain the CIA Triad in cryptographic terms
2. ✅ Describe HTTPS protection at a technical level
3. ✅ Understand why bcrypt/Argon2 is used for password hashing (not SHA-256)
4. ✅ Trace a digital signature from creation to verification
5. ✅ Walk through a TLS handshake step-by-step
6. ✅ Read and interpret a digital certificate and its trust chain
7. ✅ Apply a security mindset: HTTPS ≠ trustworthy website
8. ✅ Evaluate systems for cryptographic weaknesses

---

## 🔄 Concept Progression Map

```
RECAP          →  REAL-WORLD       →  MECHANISMS         →  TRUST SYSTEMS
───────────────────────────────────────────────────────────────────────────
Cryptography   →  HTTPS, WhatsApp  →  Hash Functions      →  PKI Certificates
Definition        Device Encrypt      Digital Signatures     Chain of Trust
CIA Triad         (3 scenarios)       TLS Handshake          Cert Transparency

Confidentiality + Integrity + Authenticity = TRUST
```

---

## ❓ Checkpoint Questions

| Timing | Question |
|--------|----------|
| After Topic 1 | "When would you use symmetric vs asymmetric encryption?" |
| After Topic 3 | "Does the same password always produce the same hash? What's the problem with that?" |
| After Topic 5 | "Which cryptographic primitives are used in each step of the TLS handshake?" |
| Closing | "Does HTTPS guarantee a website is safe and legitimate? Why or why not?" |
| Bonus Challenge | "Design a secure messaging app — how do encryption, hashing, and signatures each contribute?" |

---

*DECI Cybersecurity Program · Advanced Cryptography for System Protection*
