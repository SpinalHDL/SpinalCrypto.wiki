# Overview

All padding algorithms are using the ***PaddingIO*** interface. 

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/interface_PaddingIO.png" alt="Interface PaddingIO"/>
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
    <td>A pulse to initialize the padding</td>
  </tr>
  <tr>
    <td rowspan="4">cmd</td>
    <td rowspan="4">Stream[Fragment]</td> 
    <td>valid/ready</td>
    <td>Bool</td> 
    <td>Stream handshake</td>
  </tr>
  <tr>
    <td>data</td>
    <td>Bits</td> 
    <td>A part of the data to pad</td>
  </tr>
  <tr>    
    <td>size</td>
    <td>UInt</td> 
    <td>The number of symbol valid in the data</td>
  </tr>
  <tr>    
    <td>last</td>
    <td>Bool</td> 
    <td>Last message sent</td>
  </tr>
  <tr>
    <td rowspan="3">rsp</td>
    <td rowspan="3">Stream[Fragment]</td> 
    <td>valid/ready</td>
    <td>Bool</td> 
    <td>Stream handshake</td>
  </tr> 
  <tr>
    <td>data</td>
    <td>Bits</td> 
    <td>data padded</td>
  </tr>
  <tr>    
    <td>last</td>
    <td>Bool</td> 
    <td>Last data sent</td>
  </tr>
</table>



# Timings

Below, the timing representation of hash :

<!---
{signal: [
  {name: 'clk',       wave: 'p....|.......'},
  {},
  {name: 'init', wave : '010..|.......'},
  {},
  ['CMD',
    {name: 'valid',  wave: '0.1..|......0'},
    {name: 'ready',  wave: '0.1..|0....10'},
    {name: 'data',   wave: 'x.444|4.....x', data: ["data","data", "data", "data"]},
    {name: 'size',   wave: 'x....|4.....x', data: ["size"]},
    {name: 'last',   wave: 'x.0..|1.....x'},
  ],
  {},
  ['RSP', 
    {name: 'valid',  wave: '0....|.1....0'},
    {name: 'ready',  wave: '0....|.....10'},
    {name: 'data',   wave: 'x....|.3....x', data: ["data"]},
    {name: 'last',   wave: 'x.0..|.1....x'},
  ]
]
}
--->


<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/timing_PaddingIO.png" alt="PaddingIO"/>
</p>
