# Overview

Key-Hash message authentication code (HMAC) is a type of MAC (Message Authentication Code) which is used to verify the integrity and the authenticity of a message. HMAC is computed by using a secret key and a hash function (MD5, SHA-1, SHA-2, ...). 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/algo_HMAC.png" alt="HMAC"/>
</p>

# Core available
* HMACCore_Std

# Spinal Interface

## Overview
The HMAC core is useding the ***HMACCoreStdIO*** interface.

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/interface_HMACCoreIO.png" alt="interface HMAC CoreIO"/>
</p>

## Interface

<table>
  <tr>
    <th>Interface</th>
    <th>Type</th> 
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>init</td>
    <td>Bool</td> 
    <td>init</td>
    <td>A pulse to initialize the HMAC</td>
  </tr>
  <tr>
    <td rowspan="5">cmd</td>
    <td rowspan="5">Stream[Fragment]</td> 
    <td>valid/ready</td>
    <td>Stream handshake</td>
  </tr>
    <tr>
    <td>key</td>
    <td>Key</td>
  </tr>
  <tr>
    <td>msg</td>
    <td>A part of the message to hash</td>
  </tr>
  <tr>    
    <td>size</td>
    <td>The size of the msg signal</td>
  </tr>
  <tr>    
    <td>last</td>
    <td>Last message sent</td>
  </tr>
  <tr>
    <td rowspan="2">rsp</td>
    <td rowspan="2">Flow</td> 
    <td>valid</td>
    <td>Data valid</td>
  </tr> 
  <tr>   
    <td>hmac</td>
    <td>hmac computed</td>
  </tr>
</table>

## Timing

<!---
{signal: [
  {name: 'clk',       wave: 'p....|.....|..'},
  {},
  {name: 'init', wave : '010........|..'},
  {},
  ['CMD',
    {name: 'valid',  wave: '0.1..|.01..|.0'},
    {name: 'ready',  wave: '0....|10...|10'},
    {name: 'key',    wave: 'x.4..|.x4..|.x', data: ["key","key"]},
    {name: 'msg',    wave: 'x.4..|.x4..|.x', data: ["msg","msg"]},
    {name: 'size',   wave: 'x.4..|.x4..|.x', data: ["size","size"]},
    {name: 'last',   wave: 'x.0..|.x1..|.x'},
  ],
  {},
  ['RSP', 
    {name: 'valid', wave: '0....|0....|10'},
    {name: 'hmac', wave: 'x....|....|.3x', data: ["hmac"]},
  ]
]
}
--->


<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/timing_HmacCoreIO.png" alt="timing HMAC CoreIO"/>
</p>

# Measure

|  Core       | Target                | Performance | Aera | RAM  |
|    :---:    | :----:                |    :---:    |------|------|
| *_Std       | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.hash._
import spinal.crypto.hash.md5._

val md5  = new MD5Core_Std()
val hmac = new HMACCore_Std(HMACCoreStdGeneric(md5.g.hashBlockWidth, md5.g))

hmac.io.hashCore <> md5.io
hmac.io.hmacCore <> ... // connect the hmac interface 

```