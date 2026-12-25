# the safety check hid the bug

my laptop can do 33 million billion calculations a second. on one core.

that is what my own tool told me, anyway.

## the tool

whichwall answers one question about a loop: is it waiting for memory, or for arithmetic? it measures how fast one core can do each, then compares that with what your loop needs.

to find the arithmetic limit, it runs multiply-and-add on a tiny array that fits in cache, times it, and divides.

```
one core: 13.4 GB/s from memory, 33000000.0 Gflop/s scalar
```

the memory number is believable. the other one is not. the real answer on this machine turned out to be around 12.

## a clock that says zero

the timed part was short, much less than a millisecond. on some windows machines the clock go reads only moves about every half millisecond. so most of the time the start and the end were the same tick, and the loop took exactly zero nanoseconds.

that should have been loud. dividing by zero in floating point gives you infinity, and "infinity Gflop/s" is hard to miss.

but i had already thought of that.

```go
return max(times[len(times)/2], 1e-6) // a coarse clock can read zero
```

look at the comment. the problem was known, written down, and then covered up. instead of failing, zero became a very small number, and a very small number became a very large result with a unit after it.

## what caught it

not the unit tests. they passed. they checked the arithmetic and the verdicts, and both were right for the numbers they were given.

what caught it was `-check`, a mode that times real loops and prints them next to what the tool predicted:

```
flops/byte   wall     predicted    measured
8.12         memory   0.597 ns     5.355 ns
```

a loop full of arithmetic, and the tool says memory is the problem. off by nine times.

## the fix

delete the minimum. then make a zero impossible instead of hiding it: keep doubling the number of passes until the timed part is long next to a clock tick.

```go
for passes := 1; ; passes *= 2 {
	if took := timePasses(passes, f); took >= atLeast {
		return passes, took
	}
}
```

the arithmetic limit became 12.0 Gflop/s.

the rule i kept: **if a value cannot happen, do not replace it with one that can.** stop, or fix the thing that made it.

## what is still wrong

the tool is better, not finished. in three runs of its own check, only 7 of 15 timings landed in the range it predicts, and the worst was 34% over the top of it. when i wrote this i did not know why.

that is in the readme too. a tool that measures things should say how wrong it is.

the code is at [github.com/theNeuralHorizon/whichwall](https://github.com/theNeuralHorizon/whichwall).
