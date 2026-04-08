**SECTION 4: Secure Email with ProtonMail, GPG and Digital Rights**
Made by Joselyn Laguna, Ashley Espinoza y Luis Villarreal

** Research Questions**

**1. What is asymmetric encryption (public/private key) and how does it work in the context of GPG? What is the difference between encrypting a message and digitally signing it?**
Asymmetric encryption uses a mathematically linked key pair: a public key and a private key. As Villanueva (2023) states, "the public key is used for encrypting files, while its corresponding private key is used for decrypting them." In GPG, when a sender wants to send a confidential message, they encrypt it using the recipient's public key, ensuring that no intermediary can read the content.

Encrypting a message guarantees confidentiality, because only the intended recipient can read it. Digitally signing a message guarantees authenticity and integrity. According to Ellingwood (2017), "the sender of a message can sign the message with their private key. The public key that the receiver has can be used to verify that the signature is actually being sent by the indicated user", ensuring non-repudiation of the message.

**2. Compare ProtonMail, Gmail, and Outlook in terms of: (a) encryption at rest, (b) encryption in transit, (c) end-to-end encryption, (d) provider privacy policies and data access, and (e) legal jurisdiction.**
| Aspect | ProtonMail | Gmail | Outlook |
| :--- | :--- | :--- | :--- |
| **Encryption at rest** | Yes — AES-256, zero-access; even Proton cannot read message content (Bodekaer, 2025) | Yes — encrypted at rest but Google retains access to decryption keys (Wetzig, 2026) | Yes — AES-256 but Microsoft retains server access (Wetzig, 2026) |
| **Encryption in transit** | Yes — TLS standard (Lena, 2025) | Yes — TLS standard (Baghdasaryan, 2025) | Yes — TLS, opportunistic (Wetzig, 2026) |
| **End-to-end encryption** | Yes — default between Proton users; PGP available for external recipients (Lena, 2025) | No — CSE available only for enterprise Workspace editions, not free accounts (Baghdasaryan, 2025) | No — S/MIME and OME optional, requires configuration (Wetzig, 2026) |
| **Provider data Access** | Zero-access architecture; no scanning or advertising; minimal logging (Bodekaer, 2025) | Full server access; previously scanned content for ads; still collects behavioral data (Lena, 2025) | Full access for compliance and service purposes (Wetzig, 2026) |
| **Legal jurisdiction** | Switzerland — strong privacy laws, limited government data requests (Wetzig, 2026) | USA — subject to CLOUD Act and government subpoenas (Wetzig, 2026) | USA — same jurisdiction as Gmail (Wetzig, 2026) |

**3. What is the PKI model based on certification authorities (CAs), and list two advantages and two disadvantages compared to the Web of Trust?**
The PKI model based on certification authorities (CAs) is a hierarchical trust model. In this model, a CA works as a trusted third party that verifies identities and issues digital certificates, linking a public key with a person, organization, device, or system. 

| Aspect | PKI based on CAs | Web of Trust |
| :--- | :--- | :--- |
| **Definition** | Hierarchical model with a Certificate Authority as a trusted third party (Intercede, 2024). | Decentralized model where users sign and validate each other’s keys (Intercede, 2024). |
| **Advantage 1** | Clearer and more standardized trust path (Entrust, n.d.). | No single point of failure; trust is distributed. |
| **Advantage 2** | Easier to manage on a large scale for governments/companies. | Flexible and independent of central entities. |
| **Disadvantage 1** | Heavy dependency on the CA; if compromised, the whole chain fails. | Hard to manage at scale; trust built person by person. |
| **Disadvantage 2** | Requires formal infrastructure and administration (HSMs, etc). | Less practical for standardized validation in large organizations. |

**4. Research the EU General Data Protection Regulation (GDPR) and Ecuador's Organic Law on Personal Data Protection. What rights do they grant citizens regarding email and digital surveillance? (Create a comparative table).**
| Aspect to Compare | GDPR (EU) | LOPDP (Ecuador) |
| :--- | :--- | :--- |
| **Automated decisions** | Protection against profiling and automated scrutiny (Art. 22). | Right not to be subject to decisions based on automated habits (Art. 20). |
| **Right to Object** | Users may object to processing metadata/history (Art. 21). | Subject may cease processing when it violates rights (Art. 16). |
| **Right to be Forgotten** | Immediate deletion if data is no longer necessary (Art. 17). | Definitive deletion when retention is unjustified (Art. 15). |
| **Right of Access** | Right to know why, how, and with whom data is shared (Art. 15). | Obtain information on monitoring origin and third parties (Art. 13). |
| **Transparency** | Clear notification at the moment of collection (Art. 13). | Accessible information on processing purposes (Art. 12). |

**5. What is email metadata? Why doesn't content encryption protect metadata, and what are the privacy implications?**
Email metadata describes the message (IP, server, date, recipient, subject). Content encryption does not protect it because mail agents need it for routing (Peremore, 2024). This allows for traffic analysis, revealing sensitive behavioral patterns even if the body is hidden (Cloudflare, n.d.).

---

** Technical Reflection on Privacy**
The transition from traditional mail services like Gmail or Outlook to zero-access architectures like ProtonMail represents a fundamental shift in digital sovereignty. While asymmetric encryption (GPG) effectively shields the content of our communications, the persistence of readable metadata remains a critical vulnerability. As observed in this research, metadata allows external observers to map social and behavioral graphs without ever breaking the encryption of the message body.

Furthermore, the legal comparison between the GDPR and Ecuador's LOPDP shows a global effort to return control to the citizen through rights like "The Right to be Forgotten" and "Access." However, technical implementation must go hand-in-hand with law; a "Right to Object" is meaningless if the infrastructure (CAs or centralized servers) is compromised. True privacy, therefore, requires a hybrid approach: robust legal frameworks and a decentralized or zero-knowledge technical foundation that guarantees non-repudiation and integrity through digital signatures.
