# Light wallet

This will cover methods used by lightWallet in order to encrypt and decrypt data, most importantly Current Random Generation, Salt, etc….

## Salt Generation Component

eth_lightwallet generates a random 32byte salt via `generateSalt`. `generateSalt` uses Bitcore 0.15 `getRandomBuffer`.

* `getRandomBuffer`

If in browser it uses

* `window.crypto.getRandomValues`

* `window.mscrypto.getRandomValues` IE11

more info
[window.crypto.getRandomValues](https://developer.mozilla.org/en-US/docs/Web/API/Window/crypto)

if in NODE environment
it uses `crypto.getRandomBytes` from Node

more info [crypto](https://nodejs.org/api/crypto.html#crypto_crypto_randombytes_size_callback)

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/salt.png "Logo Title Text 1")

`window.crypto.getRandomValues` is a standard crypto library for browsers

## Key Derivation Component (SCRYPT)

Takes password and salt generates a key with a given length N.

in lightwallet original implementation 32bytes was used, currently generated key is size of N where N is input.

SCRYPT algorithm is used. [Scrypt-async](https://github.com/dchest/scrypt-async-js)

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/scrypt.png "Logo Title Text 1")

### Secret Store Encryption (Component)

Used to encrypt all critical data in a keystore (vault). given a random nonce and a derived key. This component encrypts a given secret.

`nacl.secretbox` is used to store data `secretbox` implements
`xsalsa20-poly1305.`

to generate random nonce nacl.randomBytes is used which uses `crypto.getRandomValues` in its core

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/keystore.png "Logo Title Text 1")

### Mnemonic Random Generation (Seed Component)

Takes dictionary language and entropy size as inputs and generates a random generated Mnemonic seed.

uses `crypto.generateRandomBytes` to generate a random entropy. Extra external entropy can be given, which in is same function used in salt generation.

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/seed.png "Logo Title Text 1")

### EC Curve and Key Pair Generation

`elliptic": "^3.1.0"` is mainly used currently latest version is `v6.4.0` SHOULD UPDATE.
used curve `secp256k1` 

read more: [elliptic](https://github.com/indutny/elliptic)


## Flow

### Create Wallet

Given a seed and derivation path a Root Key is calculated using `Mnemonic.toHDPrivateKey` is used first to generate a private key from a given seed then `bitcore.HDPrivatekey` is called with hdpath as input to generate a private key based on a specific derivation path.

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/create.png "Logo Title Text 1")

### Recover Wallet
Uses same flow as above but with a given seed as input

### Generate address

Before a wallet can be used to a new address needs to be generated this is called with `generateNewAddress`.

This method generates a new priv/pub key pair. encrypts stores private key wallet and stores an address

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/address.png "Logo Title Text 1")

## Keystore 

### Data Structure

`serialize` stores a serialized instance of a given wallet, any element with `enc` in the beginning is encrypted with keystore encryption separately as:

```
encData
nonce
```

The full data structure is represented as 
```
    encSeed: this.encSeed,
    encHdRootPriv: this.encHdRootPriv,
    addresses: this.addresses,
    encPrivKeys: this.encPrivKeys,
    hdPathString: this.hdPathString,
    hdIndex: this.hdIndex,
    version: this.version
```

![alt text](https://raw.githubusercontent.com/wiki/Neufund/eth-lightwallet/Data.png "Logo Title Text 1")

### Migration

Migration can be easily done by decrypting old and generating new wallet by either

1 - acquiring password and salt

2 - generating a new wallet via seed
