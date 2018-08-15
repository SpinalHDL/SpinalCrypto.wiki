# Overview


SHA3 for Secure Hash Algorithm is a family of cryptographic hash functions. SHA3 is composed of four hash functions : **SHA-224, SHA-256, SHA-384, SHA-512**. 


<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/algo_SHA3.png" alt="SHA3"/>
</p>


# Core available
* ***SHA3Core_Std*** uses the [HashCoreIO](https://github.com/SpinalHDL/SpinalCrypto/wiki/HashCoreIO) interface. 

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.hash.sha3._

val core = new SHA3Core_Std(SHA3_512) // SHA3_224, SHA3_256, SHA3_384, SHA3_512
```

