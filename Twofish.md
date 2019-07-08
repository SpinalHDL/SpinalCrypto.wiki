# Overview

Twofish is a symmetric-key algorithm. Twofish encrypts/decrypts blocks of 128-bit and can use a key of 128/192/256-bit.

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/algo_twofish.png" alt="Twofish"/>
</p>


# Core available
* ***Twofish_Std*** works in encryption/decryption with keys-length of 128/192/256-bit and uses the [SymmetricCryptoBlockIO](https://github.com/SpinalHDL/SpinalCrypto/wiki/SymmetricBlockIO) interface. 

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.symmetric.towfish._

val core = new Twofish_Std(128 bits)
```