## Comparison Table

| Algorithm | Hard problem | Provides | Key length vs. equivalent strength | Status |
|---|---|---|---|---|
| RSA | Integer factorization | Encryption, signatures | 2048-bit minimum | Current standard; quantum-vulnerable |
| Diffie-Hellman | Discrete logarithm | Key exchange only (not encryption) | Comparable to RSA at similar bit lengths | Current standard; quantum-vulnerable |
| ElGamal | Discrete logarithm | Encryption (signature variant exists, rarely used) | Comparable to RSA at similar bit lengths | Sound but less deployed; quantum-vulnerable |
| ECC | Elliptic curve discrete logarithm | Encryption (via ECDH), signatures (via ECDSA) | ~256-bit ECC ≈ 3072-bit RSA | Current standard, preferred for constrained devices; quantum-vulnerable |

All four rely on a hard math problem a sufficiently capable quantum computer would solve efficiently — see Quantum Computing and Cryptography.

## RSA

Security rests on **integer factorization**: multiplying two large primes is fast, factoring the product back is infeasible at sufficient size. The public key is built from the product, and the private key depends on the primes. Used for encryption, signatures, and certificates throughout PKI. Needs much longer keys than ECC for equivalent strength (see [[Cryptographic Keys]]).

## Diffie-Hellman Key Exchange

Not an encryption algorithm but a **key exchange protocol**: two parties with no prior secret derive the *same* shared secret over a channel an eavesdropper can watch in full, without transmitting the secret itself (one of the three answers to the key distribution problem in [[Symmetric Key Management]]). Each side combines public starting values with its own **private** value, exchanges the result, and combines the other's result with its private value. Security rests on the **discrete logarithm problem**.

Diffie-Hellman alone doesn't **authenticate** either party, so it is vulnerable to a man-in-the-middle attack that sets up separate secrets with each side. It is paired with authentication such as certificate-backed signatures (see [[Public Key Infrastructure]]). The shared secret typically becomes a symmetric session key (see [[Asymmetric Key Algorithms]]). **ECDH** is the elliptic-curve variant used throughout modern TLS.

## ElGamal

Also built on the **discrete logarithm problem**. Used mainly for **encryption**, on a Diffie-Hellman-style key agreement. A signature variant exists but is rarely used. Ciphertext is roughly **double** the plaintext size, one reason it is less deployed than RSA or ECC.

## Elliptic Curve Cryptography (ECC)

Security rests on the **elliptic curve discrete logarithm problem**: points on a curve combine easily, but finding how many times a point was combined with itself is infeasible. It is harder per bit than factoring, so ECC reaches equivalent strength at much shorter keys, with faster computation and less bandwidth and storage, which is why it is preferred for mobile devices, smart cards, and IoT.

ECC is a mathematical foundation, not one algorithm: **ECDH** (key exchange) and **ECDSA** (signatures) are the named implementations.

## Merkle-Hellman Knapsack (Broken, Historical)

An early asymmetric cryptosystem based on the **subset-sum (knapsack) problem** rather than factoring or discrete logs. It is a well-known cautionary example precisely because it is **broken** — cryptanalysts found a way to exploit the specific mathematical structure used to hide the "easy" knapsack inside a "hard" one, recovering the private key. Worth recognizing by name as a historical, now-insecure asymmetric algorithm, distinct from RSA/Diffie-Hellman/ElGamal/ECC above, all of which remain secure today.
