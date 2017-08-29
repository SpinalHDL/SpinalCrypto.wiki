# Overview

All symmetric algorithms are using the ***SymmetricCryptoBlockIO*** interface. 


<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/interface_SymmetricBlockIO.png" alt="Interface SymmetricBlockIO"/>
</p>

# Interface 

<table>
  <tr>
    <th colspan="2">Interface</th> 
    <th colspan="2">Signal</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan="4">cmd</td>
    <td rowspan="4">Stream</td> 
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
    <td rowspan="2">rsp</td>
    <td rowspan="2">Flow</td> 
    <td>valid</td>
    <td>Bool</td>
    <td>Data valid</td>
  </tr> 
  <tr>   
    <td>block</td>
    <td>Bits</td>
    <td>The block encrypted/decrypted</td>
  </tr>
</table>

*this signal is optional 

# Timings

The timing representation of an encrypt operation looks like as below :

<!--- Waveform data 

{signal: [
  {name: 'clk',       wave: 'p....|...'},
  {},
  ['CMD',
  	{name: 'valid', wave: '0.1..|.0.'},
   	{name: 'ready', wave: '0....|10.'},
   	{name: 'key',   wave: 'x.4..|.x.', data: ["key"]},
  	{name: 'block', wave: 'x.4..|.x.', data: ["din"]},
  	{name: 'enc',   wave: 'x.1..|.x.'},
  ],
  {},
  ['RSP', 
    {name: 'valid', wave: '0....|10.'},
    {name: 'block', wave: 'x....|3x.', data: ["dout"]},
  ]
]
}
--->

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/timing_symmetricBlockIO.png" alt="Timing SymmetricBlockIO"/>
</p>