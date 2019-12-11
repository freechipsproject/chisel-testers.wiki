# The FAQ

***

Q: I'm getting an error with ```poke(c.unsigned_32_bit_input, 0xfffffff)```

A: This is a scala problem.  The 0xffffffff is being converted to -1, before being coerced to a BigInt. The simple fix is to mark the input value as a long like this ```poke(c.unsigned_32_bit_input, 0xfffffffL)```, note the **L** at the end of the number.  This same problem can occur when testing values with **expect**

***
Q: How can I get a VCD dump?

A: You must invoke your PeekPokeTester using the `Driver.execute` method.
The Simplest method is as follows.
Using the example from the Section **Using the PeekPokeTester**, instead using the following invocation
```scala
    chisel3.iotesters.Driver.execute(Array("--generate-vcd-output", "on"), () => new RealGCD2) { c =>
      new GCDPeekPokeTester(c)
    } should be(true)
```

The vcd file will be written in the target directory of your test, usually something like `test_run_dir/examples.FixedPointSpec1453756783` and will usually have the name <DutName.vcd> or sometimes dump.vcd. There are a number of programs that can display the VCD file, a decent free one is [GtkWave](http://gtkwave.sourceforge.net/)

***
Q: How can I see other options?

A: The `Driver.execute` method takes an array of command line parameter style strings.
To see all the available options add "--help" to the first argument array.
There are a lot of options, some are for the testers many others are for chisel and firrtl the underlying backends.
