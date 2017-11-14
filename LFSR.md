There are two type of Linear-feedback-shift-register (LFSR) : 
* Fibonacci
* Galois

# Fibonacci

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/lfsr_fibonacci.jpg" alt="LFSR Fibonacci"/>
</p>

## Examples 

```scala
import spinal.crypto.misc.LFSR

// LFSR with XOR and period (2^n-1)
val reg = Reg(Bits(8 bits)) init(10)
reg := LFSR.Fibonacci(reg, p"x^8 + x^6 + x^5 + x^4 + 1") // feedback polynomial 
reg := LFSR.Fibonacci(reg, Seq(8, 6, 5, 4))              // taps


// LFSR with XNOR and the periods extended (2^n)
val reg1 = Reg(Bits(8 bits)) init(10)
reg1 := LFSR.Fibonacci(reg1, p"x^8 + x^6 + x^5 + x^4 + 1", LFSR.XNOR, extendsPeriod = true)
```

# Galois

<p align="center">
    <img src="/SpinalHDL/SpinalCrypto/wiki/images/lfsr_falois.jpg" alt="LFSR Galois"/>
</p>

## Examples 

```scala
import spinal.crypto.misc.LFSR

// LFSR with XOR and period (2^n-1)
val reg = Reg(Bits(8 bits)) init(10)
reg := LFSR.Galois(reg, p"x^8 + x^6 + x^5 + x^4 + 1") // feedback polynomial 
reg := LFSR.Galois(reg, Seq(8, 6, 5, 4))              // taps

// LFSR with XNOR and the periods extended (2^n)
val reg1 = Reg(Bits(8 bits)) init(10)
reg1 := LFSR.Galois(reg1, p"x^8 + x^6 + x^5 + x^4 + 1", LFSR.XNOR, extendsPeriod = true)
```