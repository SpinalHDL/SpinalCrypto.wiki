# Overview


SHA2 for Secure Hash Algorithm is a family of cryptographic hash functions. SHA2 is composed of six hash functions : **SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, SHA-512/256**. 

 
<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/algo_SHA2.png" alt="SHA2"/>
</p>


# Core available
* ***SHA2Core_Std*** uses the [HashCoreIO](https://github.com/SpinalHDL/SpinalCrypto/wiki/HashCoreIO) interface. 

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.hash.sha2._

val core = new SHA2Core_Std(SHA2_256) // SHA2_224, SHA2_256, SHA2_384, SHA2_512, SHA2_512_224, SHA2_512_256
```