# Overview

MD5 for Message Digest is a hash function which takes as input a message of arbitrary length and produce as output a 128-bit hash value. 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/MD5_Algo.png" alt="MD5_Algo"/>
</p>


# Core available
* MD5Core_Std

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.hash.md5._

val core = new MD5Core_Std()
```