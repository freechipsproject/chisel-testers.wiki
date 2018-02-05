# The FAQ

***

Q: I'm getting an error with ```poke(c.unsigned_32_bit_input, 0xfffffff)```

A: This is a scala problem.  The 0xffffffff is being converted to -1, before being coerced to a BigInt. The simple fix is to mark the input value as a long like this ```poke(c.unsigned_32_bit_input, 0xfffffffL)```, note the **L** at the end of the number.  This same problem can occur when testing values with **expect**

***
Q: How can I get a VCD dump from the interpreter back end?

A: You must invoke your PeekPokeTester using the `Driver.execute` method.
The Simplest method is as follows.
Using the example from the Section **Using the PeekPokeTester**, instead using the following invocation
```scala
    chisel3.iotesters.Driver.execute(Array("--fint-write-vcd"), () => new RealGCD2) { c =>
      new GCDPeekPokeTester(c)
    } should be(true)
```
The execute method takes an array of command line parameter style strings.
To see all the available options replace "--fint-write-vcd" with "--help"
