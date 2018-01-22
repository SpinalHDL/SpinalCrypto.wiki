# Overview

The Triple Data Encryption Standard (3DES or Triple DES) is a symmetric-key algorithm which applies the [DES](https://github.com/SpinalHDL/SpinalCrypto/wiki/DES) algorithm three times to each data block. The key size is 3*64-bit = 192-bit. 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/algo_3DES.png" alt="3DES"/>
</p>

# Core available
* ***TripleDESCore_Std*** works in encryption/decryption and uses the [SymmetricCryptoBlockIO](https://github.com/SpinalHDL/SpinalCrypto/wiki/SymmetricBlockIO) interface. 

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.symmetric.des._

val core = new TripleDESCore_Std()
```