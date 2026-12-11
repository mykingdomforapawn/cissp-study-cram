## Why Quantum Computing Threatens Crypto

Quantum computers use different computation (qubits, superposition) that makes certain hard-math problems, the ones most asymmetric crypto relies on, solvable in practical time rather than just faster than classical limits (see Work Function in [[Crypto Mathematics]]).

## The Two Relevant Algorithms

- **Shor's algorithm** efficiently factors large numbers and solves discrete logarithms. This directly breaks RSA (factoring), Diffie-Hellman and ElGamal (discrete logs), and ECC (elliptic curve discrete logs).
- **Grover's algorithm** gives a quadratic speedup for brute-forcing symmetric keys and hashes, not an outright break. A 128-bit AES key drops to roughly 64 bits of effective strength, fixed simply by doubling the key length.

Quantum computing is therefore an **asymmetric-crypto-breaking** threat more than a symmetric one, which is why post-quantum efforts focus on replacing asymmetric algorithms. Large-scale quantum computers capable of this do not exist yet, so it is a forward-looking risk, not a present break.

## Post-Quantum Cryptography

A new generation of asymmetric algorithms designed to resist attack by both classical *and* quantum computers — specifically, algorithms that don't rely on factoring or discrete logarithms. This is the practical response to RSA, Diffie-Hellman, ElGamal, and ECC all being vulnerable to a sufficiently capable quantum computer.

Even though large-scale quantum computers don't exist yet, migration is already underway because of **"harvest now, decrypt later"**: an adversary can capture and store encrypted traffic today, then decrypt it retroactively once quantum computing matures. Data that needs to stay confidential for years is already at risk under today's asymmetric algorithms, which is why standardization and migration started well ahead of the quantum threat actually materializing.

This is a direct, concrete instance of the crypto-agility principle described in Symmetric Key Management: systems designed to swap algorithms without a full redesign will migrate to post-quantum algorithms far more easily than systems with RSA or ECC hardcoded throughout.

NIST has been selecting and publishing post-quantum algorithm standards.
