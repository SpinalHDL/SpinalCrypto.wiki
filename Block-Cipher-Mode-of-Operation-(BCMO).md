# Overview

Block cipher mode of operation ca be used with any symmetric algorithms implemented with the [SymmetricCryptoBlockIO](https://github.com/SpinalHDL/SpinalCrypto/wiki/SymmetricBlockIO) interface. 

# Interface BCMO_Std

<table>
  <tr>
    <th colspan="2">Interface</th> 
    <th colspan="2">Signal</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan="6">cmd</td>
    <td rowspan="6">Stream</td> 
    <td>valid/ready</td>
    <td>Bool</td>
    <td>Stream handshake</td>
  </tr>
  <tr>
    <td>key</td>
    <td>Bits</td>
    <td>The key used for the encryption/decryption</td>
  </tr>
  <tr>    
    <td>iv*</td>
    <td>Bits</td>
    <td>Initialization Vector</td>
  </tr>
  <tr>    
    <td>block</td>
    <td>Bits</td>
    <td>The block message to encrypt/decrypt</td>
  </tr>
  <tr>    
    <td>enc*</td>
    <td>Bool</td>
    <td>Mode encrypt (1) or decrypt (0)</td>
  </tr>
  <tr>   
    <td>mode</td>
    <td>BCMO_Std_CmdMode</td>
    <td>INIT/UPDATE</td>
  </tr>
  <tr>
    <td rowspan="2">rsp</td>
    <td rowspan="2">Flow</td> 
    <td>valid</td>
    <td>Bool</td>
    <td>Data valid</td>
  </tr> 

</table>

*this signal is optional 

# Block Cipher Mode of Operation 

## Electronic Codebook (ECB)

```scala
import spinal.core._
import spinal.lib._
import spinal.crypto.symmetric.des.DESCore_Std
import spinal.crypto.symmetric._

val core     = new DESCore_Std()
val chaining = ECB_Std(core.io.g, ENC_DEC)
chaining.io.core <> core.io
chaining.io.bcmo <> ...
```

## Cipher Block Chaining (CBC)

```scala
import spinal.core._
import spinal.lib._
import spinal.crypto.symmetric.des.DESCore_Std
import spinal.crypto.symmetric._

val core     = new DESCore_Std()
val chaining = CBC_Std(core.io.g, ENC_DEC)
chaining.io.core <> core.io
chaining.io.bcmo <> ...
```


## Output Feedback (OFB)

```scala
import spinal.core._
import spinal.lib._
import spinal.crypto.symmetric.des.DESCore_Std
import spinal.crypto.symmetric._

val core     = new DESCore_Std()
val chaining = OFB_Std(core.io.g, chainingMode = ENC_DEC, algoMode = ENCRYPT) 
chaining.io.core <> core.io
chaining.io.bcmo <> ...
```

## Cipher Feedback (CFB)

```scala
import spinal.core._
import spinal.lib._
import spinal.crypto.symmetric.des.DESCore_Std
import spinal.crypto.symmetric._

val core     = new DESCore_Std()
val chaining = CFB_Std(core.io.g, chainingMode = ENC_DEC, algoMode = ENCRYPT) 
chaining.io.core <> core.io
chaining.io.bcmo <> ...
```
