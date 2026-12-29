# Quantum-safe networking: reading a VPN design

**Notebook.** The session connected post-quantum cryptography with IPsec, IKEv2, hybrid key establishment, forward secrecy and the risk of “harvest now, decrypt later.” The question I want to answer first is what each component actually does.

| Role | Examples | What it does |
| --- | --- | --- |
| Key establishment | ML-KEM | Helps two parties establish shared key material. |
| Digital signatures | ML-DSA, SLH-DSA | Allow a verifier to check a signature against a public key. |
| Symmetric encryption | AES | Encrypts data under a shared key as part of a suitable mode or protocol. |
| Hashing | SHA-2, SHA-3 | Produces a digest. Hashing is not reversible encryption. |

**Is SHA-3 better than AES?** They solve different problems. For a VPN, identify how peers authenticate, how keys are established and how traffic is protected. A hybrid design combines classical and post-quantum mechanisms. Forward secrecy and post-quantum protection are distinct properties.

**Proposed review:** Make a diagram of a lab tunnel. Label the negotiated algorithms from sanitized status output, not just the configured preferences. Mark anything the output does not establish as unknown. Use established implementations rather than designing a new cipher.

[NIST post-quantum cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
