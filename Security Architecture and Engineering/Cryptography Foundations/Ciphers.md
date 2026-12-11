Classic ciphers illustrate the substitution and transposition building blocks (see [[Core Crypto Concepts]]) that every modern cipher still relies on.

## Codes vs. Ciphers

- **Code** — operates on *meaning*: whole words or phrases map to other words or phrases (e.g., "Attack at dawn" → "Blue Jay"). Requires a shared codebook, doesn't scale, and can't represent arbitrary messages that aren't already in the book.
- **Cipher** — operates on *individual characters or bits*, regardless of meaning. Any message can be enciphered, which is why every modern cryptosystem is built on ciphers, not codes.

## Substitution Ciphers

Replace plaintext elements with other symbols, without reordering them.

### Caesar Cipher

Shifts every letter by a fixed number of positions (shift of 3: A→D). The key is the shift, only 25 possible values, so it is trivially broken by brute force.

### Vigenère Cipher

A **polyalphabetic substitution** cipher: a repeating keyword picks a different shift for each letter, so the same plaintext letter maps to different ciphertext letters. This defeats simple frequency analysis, but it is still breakable once the keyword length is found.

### Running Key Cipher

Uses a very long key, traditionally a book passage agreed in advance, instead of a short repeating keyword. The key is as long as the message and does not repeat in a short cycle, so it resists the frequency analysis that breaks Vigenère.

## Transposition Ciphers

Rearrange the order of the plaintext elements without changing them. Example: a **rail fence cipher** writes the plaintext in a zigzag across multiple rows, then reads off each row in sequence to produce the ciphertext — the letters are unchanged, only their order is scrambled.

## One-Time Pad

A cipher that is **mathematically proven unbreakable** when used correctly — the only such cipher. It XORs the plaintext with a key that meets four strict requirements:

- The key is **truly random** (not algorithmically generated).
- The key is **at least as long as the message**.
- The key is **used exactly once**, then destroyed.
- The key is **kept completely secret**, known only to sender and receiver.

Break any one of these requirements and the "unbreakable" guarantee disappears. In practice, generating and securely distributing a truly random, message-length key for every communication is impractical at scale — which is why one-time pads see niche use (e.g., historically for diplomatic/intelligence channels) rather than everyday crypto.

## Block vs. Stream Ciphers

- **Block cipher** — encrypts fixed-size chunks of plaintext (e.g., 128 bits) at a time, padding the last block if needed.
- **Stream cipher** — encrypts data one bit or byte at a time, typically by XORing it with a generated keystream (conceptually similar to a one-time pad, but the keystream is algorithmically generated rather than truly random).

Modes of operation are in [[Block Ciphers and Modes of Operation]].

## Concealment, Steganography, and Watermarking

A different approach entirely: instead of scrambling the message (encryption), **hide the fact that a message exists at all** — or, with watermarking, hide a mark whose presence is secondary to proving ownership.

- **Concealment cipher** — the real message is hidden within an innocuous-looking cover message, readable only if you know the rule (e.g., "read every 5th word").
- **Steganography** — hiding data inside another file, most commonly an image, audio, or video file, by embedding it in redundant or low-order bits that don't visibly change the cover file.
- **Digital watermarking** — a related but distinct goal: embedding identifying information (e.g., an owner's mark) into a file, not to hide a secret message, but to prove ownership or detect unauthorized copies/tampering later. Unlike steganography, a watermark doesn't need to stay perfectly invisible — some watermarks are deliberately visible as a deterrent — and it's expected to survive the file being copied, compressed, or edited, which steganographic payloads generally aren't designed to withstand.
- Key distinction from encryption: encryption makes a message unreadable but obviously present; steganography/concealment tries to make the message invisible in the first place. The two are complementary — a hidden message can also be encrypted for defense in depth.
