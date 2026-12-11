## The Key Pair

Asymmetric crypto generates a mathematically linked pair at once — a **public key** and a **private key** — rather than a single shared secret (see Symmetric vs. Asymmetric Key Use in Cryptographic Keys for the contrast). The link is one-directional in practice: the public key can be derived from the private key, but not the reverse, because doing so would require solving a computationally hard problem.

- **Public key** — distributed freely, published, handed to anyone. Used to encrypt a message *for* the key owner, or to verify a signature *made by* the key owner.
- **Private key** — never leaves the owner's possession or control. Used to decrypt messages encrypted with the matching public key, or to create a digital signature.

## Using the Pair

The two use modes (encrypt with the public key, sign with the private key) are in [[Asymmetric Key Algorithms]]. A common confusion: encrypting with your *own* private key gives no confidentiality, since anyone with your public key can decrypt it. It gives proof of origin, since only you could have produced it.

## Key Pair Generation

Each algorithm (RSA, ElGamal, ECC — see Asymmetric Algorithm Comparison) has its own mathematical method for generating a linked pair, but the generation always has to produce a public key from which the private key is computationally infeasible to recover, at the key length chosen. Generation itself relies on the same randomness requirements as any other key (see Key Creation in Symmetric Key Management) — a flawed random number generator that produces predictable private keys defeats the whole pair, regardless of key length.
