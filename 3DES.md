# Overview

The Triple Data Encryption Standard (3DES or Triple DES) is a symmetric-key algorithm which applies the [DES](https://github.com/SpinalHDL/SpinalCrypto/wiki/DES) algorithm three times to each data block.

# Core available
* TripleDESCore_Std

# Spinal Interface

# Measure

| Target| Performance | Size | RAM  |
|:----: |:---:        |------|------|
| -     | -           |  -   |   -  |


# Example

```scala
import spinalcrypto.symmetric.des._

val core = new TripleDESCore_Std()
```