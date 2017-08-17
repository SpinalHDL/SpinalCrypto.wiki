# Overview

The Data Encryption Standard (DES) is a symmetric-key algorithm. DES encrypts/decrypts blocks of 64-bit and uses a 64-bit key for each block of data. 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/DES_Algo.png" alt="DES_Algo"/>
</p>

# Core available
* DESCore_Std

# Spinal Interface

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.symmetric.des._

val core = new DESCore_Std()
```