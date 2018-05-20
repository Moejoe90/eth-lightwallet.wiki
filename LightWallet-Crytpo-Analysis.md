## Light wallet

This will cover methods used by lightWallet in order to encrypt and decrypt, most importantly the use of SCRYPT, Current Random Generation, Salt,  etc…. 

### SALT GENERATION

`generateSalt` uses Bitcore 0.15 `getRandomBuffer` to 
generate salt

- `getRandomBuffer` 

If in browser it uses 
- `window.crypto.getRandomValues` 

- `window.mscrypto.getRandomValues` IE11

more info
[window.crypto.getRandomValues](https://developer.mozilla.org/en-US/docs/Web/API/Window/crypto)

if in NODE environment
 it uses `crypto.getRandomBytes` from Node

 more info [crypto](https://nodejs.org/api/crypto.html#crypto_crypto_randombytes_size_callback) 

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/salt.png "Logo Title Text 1")


### Symmetrical key generation (SCRYPT)
Takes password and salt then generates a key with a given length 
32bytes in Original light wallet implementation currently represented with N as input.

SCRYPT algorithm is used. [Scrypt-async](https://github.com/dchest/scrypt-async-js)

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/scrypt.png "Logo Title Text 1")

### Key Store Encryption

Used to encrypt all critical data, towards key store.
`nacl.secretbox` is used to store data `secretbox` implements 
`xsalsa20-poly1305.`

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/keystore.png "Logo Title Text 1")

Mnemonic Random Generation

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/seed.png "Logo Title Text 1")

Create Wallet: