How to build a test using the PeekPokeTester 
--------------------------------------------

This will be a brief walk-through of the PeekPokeTester.  We will look at the [src/test/scala/examples/GCDSpec.scala](blob/master/src/test/scala/examples/GCDSpec.scala) example.
### A couple of imports
```scala
import chisel3._
import chisel3.util._
import chisel3.iotesters._
import org.scalatest.{Matchers, FlatSpec}
```

### The device under test.
For the purposes of this discussion we are focused on the IO ports of the circuit below
```scala
object RealGCD2 {
  val num_width = 16
}

class RealGCD2Input extends Bundle {
  val a = Bits(width = RealGCD2.num_width)
  val b = Bits(width = RealGCD2.num_width)
}

class RealGCD2 extends Module {
  val io  = new Bundle {
    val in  = Decoupled(new RealGCD2Input()).flip()
    val out = Valid(UInt(width = RealGCD2.num_width))
  }
...
```


