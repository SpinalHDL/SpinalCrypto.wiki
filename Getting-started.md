# Installation 

Execute the following commands in order to get SpinalCrypto into your sbt repository. 

```sh
# Get the last version of SpinalCrypto
git clone https://github.com/SpinalHDL/SpinalCrypto.git
git pull origin master
cd SpinalCrypto
sbt publish-local 
```

# Project configuration 

Modify your sbt as follow: 

```scala
name := "MyProject"

version := "1.0"

scalaVersion := "2.11.6"

EclipseKeys.withSource := true

libraryDependencies ++= Seq(
  "com.github.spinalhdl" % "spinalhdl-core_2.11" % "latest.release",
  "com.github.spinalhdl" % "spinalhdl-lib_2.11" % "latest.release",
  "com.github.spinalhdl" % "spinalhdl-crypto_2.11" % "latest.release"
)
```

## Example

```scala
import spinal.core._
import spinal.crypto.symmetric.des.DESCore_Std


object PlayWithSpinalCrypto{

  def main(args: Array[String]): Unit = {
    SpinalVerilog(new DESCore_Std)
  }
}
```
