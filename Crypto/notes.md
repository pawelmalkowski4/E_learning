# Notation

**Plaintext**  --**Encryption**--> **Ciphertext** --**Decryption**--> **Plaintext**

# Encryption and keys

## Symmetric

Same key for encryption and decription.

## Asymetric

**Public key** for encryption and **private key** for decrytpion.

## Keys

Large secret numbers that can be derived from the numbers, passphrases or passwords.

# Digital signature

Uses asymetric key pair, private key to **sign** and public key to **verify**.

# Secured Random Numbers

Unpredicable by nature so system can't be compromised or hacked.

# Key Exchange

Process of secure key transmission in order to establish encrypted transmission for two or more enteties.

# Hashes

Crypthographic hash functions -> transforms message to **message digest** (hash of fixed lenght) that can't be transformed back to orginal shape and "almost" can be used to identify message.

Password hashing and password hash derivation functions -> deriving hash from text and injecting random parameters (salt) and repeting the process many times in order to make it hard to crack.

# Confusion and Diffusion in Cryptography

Confusion -> each bit of the ouptput cipher depends on several parts of key and input data.
Diffusion -> changing one bit should change approximatly half of the bits in output.

# Hash functions

Maps text into integers. Collison happend if two different inputs has the same output.

Example of calculating hash:

```py
import hashlib, binascii
hashed = hashlib.sha3_256(b"Hello, world")
print("SHA3-256('Hello, world') =", hashed.hexdigest()) # digest returns a pure hash number
SHA3-256('Hello, world') = 3550aba97492de38af3066f0157fc532db6791b37d53262ce7688dcc5d461856
```

Hash functions are inreversable by desing it means that there's no fast algorith for calculating message from hash.

Hashes usualy are fixed sized meaning different sizes of input generate the same size of hash (also known as hash value/code, message digest or just hash).

Hash functions are:
 * deterministic
 * quick
 * hard to analyze -> small change in input changes a lot in ouput
 * irreversible
 * no collisions


# Simple XOR


## How it works
$a {XOR} b = a \oplus b = a \char`^ b$

$M \oplus K = D$

$D \oplus K = M$

Therefore simple xor is a symmetric algorithm (same key for encryption and decryption)

## How to break it

1. Find the key length by a procudre known as **counting coincidences**.

2. Shift the cipher text and xor it with itself. This left you with plain text.