# Overview

A cyclic redundancy check (CRC) is used for decteting error in a transmission.

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/crc.png" alt="CRC"/>
</p>


# Core available
* ***CRCCombinational*** currently tested only with crc8, crc16 and crc32


# Interface 

<table>
  <tr>
    <th colspan="2">Interface</th>
    <th colspan="2">Signal</th>
    <th>Description</th>
  </tr>
 
  <tr>
    <td rowspan="3">cmd</td>
    <td rowspan="3">Flow</td> 
    <td>valid</td>
    <td>Bool</td> 
    <td>valid</td>
  </tr>
    <tr>
    <td>data</td>
    <td>Bits</td>
    <td>Message</td>     
  </tr>
  <tr>
    <td>mode</td>
    <td>CRCCombinationalCmdMode</td>
    <td>INIT, UPDATE</td>    
  </tr>


  <tr>
    <td>crc</td>
    <td>Bits</td> 
    <td>crc</td>
    <td>Bits</td>  
    <td>CRC result</td>
  </tr>
</table>

## Timing 
<!-- 
{signal: [
  {name: 'clk',       wave: 'p.......'},
  {},
  ['CMD',
    {name: 'valid',  wave: '01010101'},
    {name: 'data',   wave: 'x..3x3x.', data: ["D0","D1"]},
    {name: 'mode',   wave: 'x4.3...x', data: ["INIT","UPDATE"]},    
  ],
  {},
   {name: 'crc', wave: 'x.3.3.3.', data: ["CRC","CRC", "CRC"]},    
]
}
-->

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/timing_crc_combinational.png" alt="CRC_Timing"/>
</p>


# Measure

|  Core          | Target                | Performance | Aera | RAM  |
|    :---:       | :----:                |    :---:    |------|------|
| Combinational  | Altera Cyclone V (C6) | -           |  -   |   -  |


# Example

```scala
import spinal.crypto.checksum._

val crcConfig = CRCCombinationalConfig(
	crcConfig = CRC32.Standard,
	dataWidth = 8 bits
)

val crc = new CRCCombinational(config)
crc.io.cmd.valid := ...
crc.io.cmd.data  := ...
crc.io.cmd.mode  := CRCCombinationalCmdMode.INIT

val result = crc.io.crc
```