# Overview

All symmetric algorithms are using the ***SymmetricCryptoBlockIO*** interface. 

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
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/symmetricBlockIO.png" alt="SymmetricBlockIO"/>
</p>
