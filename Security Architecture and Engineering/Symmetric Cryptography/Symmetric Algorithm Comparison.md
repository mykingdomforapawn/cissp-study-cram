## Comparison Table

| Algorithm | Key size | Block size | Rounds | Status |
|---|---|---|---|---|
| DES | 56 bits (effective) | 64 bits | 16 | Broken — brute-forceable |
| 3DES | 112 or 168 bits (effective ~112) | 64 bits | 48 (3×16) | Deprecated |
| IDEA | 128 bits | 64 bits | 8 | Largely superseded |
| Blowfish | 32–448 bits (variable) | 64 bits | 16 | Legacy, still unbroken |
| Skipjack | 80 bits | 64 bits | 32 | Deprecated, escrow controversy |
| RC5 / RC6 | Variable (up to 2048 bits) | Variable (32/64/128 bits) | Variable | Legacy; RC6 was an AES finalist |
| RC4 | 40–2048 bits (variable) | Stream cipher — no block | N/A | Broken — keystream biases, do not use |
| CAST-256 | 128, 160, 192, 224, or 256 bits | 128 bits | 48 | Current, secure; AES finalist |
| AES | 128, 192, or 256 bits | 128 bits | 10, 12, or 14 (by key size) | Current standard |

## DES (Data Encryption Standard)

The first US federal symmetric standard. Its 64-bit key has 8 parity bits, leaving an **effective 56-bit key**, brute-forceable since the late 1990s. No longer secure for any real use.

## 3DES (Triple DES)

Applies DES three times in an **Encrypt-Decrypt-Encrypt (EDE)** sequence with two or three distinct keys, raising effective strength toward 112 bits. Deprecated: a meet-in-the-middle attack (see [[Cryptographic Attacks]]) reduces its effective strength below the nominal key length, and three passes of an already-slow cipher make it much slower than AES.

## IDEA (International Data Encryption Algorithm)

A 128-bit-key, 64-bit-block cipher best known from early PGP. Never broken in practice, but superseded by AES.

## Blowfish

A free, unpatented DES replacement with a variable key (32–448 bits) and a 64-bit block. Unbroken, but the 64-bit block is a weakness for high-volume traffic (birthday-bound collision risk). Twofish is its successor.

## Skipjack

An NSA-designed cipher remembered for the 1990s **Clipper Chip**, which built in **key escrow**: a copy of each key held by the government, recoverable with a warrant. The objection was mandated government access, not a cryptographic flaw.

## Rivest (RC5 / RC6)

Variable key size, block size, and rounds. **RC6 was an AES finalist** that lost on evaluation criteria, not because it was broken.

## RC4

A **stream cipher** (see [[Ciphers]]) that was the default for WEP and early SSL/TLS. **Broken**: statistical biases in its keystream let an attacker recover plaintext from enough captured ciphertext without the key.

## CAST-256

A secure block cipher and AES finalist (128-bit block, 128 to 256-bit keys in 32-bit steps). Never broken, but rarely deployed since AES won.

## AES (Advanced Encryption Standard)

The current US federal and de facto global standard, based on the **Rijndael** cipher. 128-bit block, 128, 192, or 256-bit key with 10, 12, or 14 rounds (more rounds for longer keys). Won the NIST competition for security margin and performance in software and hardware. Pair it with an authenticated mode such as GCM (see [[Block Ciphers and Modes of Operation]]).
