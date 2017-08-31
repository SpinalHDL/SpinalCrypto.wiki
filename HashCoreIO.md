# Overview

All hash algorithms are using the ***HashCoreIO*** interface. 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/interface_HashCoreIO.png" alt="Interface HashCoreIO"/>
</p>

# Interface 

<table>
  <tr>
    <th colspan="2">Interface</th>
    <th colspan="2">Signal</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>init</td>
    <td>Bool</td> 
    <td>init</td>
    <td>Bool</td> 
    <td>A pulse to initialize the hash</td>
  </tr>
  <tr>
    <td rowspan="4">cmd</td>
    <td rowspan="4">Stream[Fragment]</td> 
    <td>valid/ready</td>
    <td>Bool</td> 
    <td>Stream handshake</td>
  </tr>
  <tr>
    <td>msg</td>
    <td>Bits</td> 
    <td>A part of the message to hash</td>
  </tr>
  <tr>    
    <td>size</td>
    <td>UInt</td> 
    <td>The size of the msg signal</td>
  </tr>
  <tr>    
    <td>last</td>
    <td>Bool</td> 
    <td>Last message sent</td>
  </tr>
  <tr>
    <td rowspan="2">rsp</td>
    <td rowspan="2">Flow</td> 
    <td>valid</td>
    <td>Bool</td> 
    <td>Data valid</td>
  </tr> 
  <tr>   
    <td>digest</td>
    <td>Bits</td> 
    <td>Digest message computed</td>
  </tr>
</table>



# Timings

Below, the timing representation of hash :

<!---
{signal: [
  {name: 'clk',       wave: 'p....|.....|..'},
  {},
  {name: 'init', wave : '010........|..'},
  {},
  ['CMD',
    {name: 'valid',  wave: '0.1..|.01..|.0'},
    {name: 'ready',  wave: '0....|10...|10'},
    {name: 'msg',    wave: 'x.4..|.x4..|.x', data: ["msg","msg"]},
    {name: 'size',   wave: 'x.4..|.x4..|.x', data: ["size","size"]},
    {name: 'last',   wave: 'x.0..|.x1..|.x'},
  ],
  {},
  ['RSP', 
    {name: 'valid', wave: '0....|0....|10'},
    {name: 'digest', wave: 'x....|....|.3x', data: ["dout"]},
  ]
]
}
--->


<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/timing_hashCoreIO.png" alt="HashCoreIO"/>
</p>
