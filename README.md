# AES-256 in C

AES-256 encryption written from scratch in C. No crypto libraries for the cipher itself, just the steps from the spec in one file.

I built this to understand how AES works, so it's for learning. Please don't protect real data with it.

## What it does

Encrypts a single 16-byte block with a 256-bit key:

- **Key expansion:** turns the 32-byte key into 60 words (15 round keys)
- **SubBytes:** swaps each byte using the S-box
- **ShiftRows:** rotates each row of the state
- **MixColumns:** mixes each column using multiplication in GF(2^8)
- **AddRoundKey:** XORs in the round key

There are 14 rounds, and the last one skips MixColumns.

## Running it

It uses the Windows crypto API for random key generation, so it needs Windows. With GCC (MinGW), replacing `aes.c` with the source file's name if it's different:

```
gcc aes.c -o aes
./aes
```

You should see:

```
8ea2b7ca516745bfeafc49904b496089
```

That matches the AES-256 example in Appendix C.3 of FIPS 197. The key and plaintext from that example are hardcoded. For a random key, uncomment `gen_key(key);` in `main`.


## Links

- [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final): the official AES spec
