# recovery is code that crashes too

every "crash safe" program has a piece of code that runs after the crash. it reads the log, fixes the data and carries on.

that code runs on the same machine, with the same power supply. so what happens if it dies halfway?

i had been building tornstate, a small go library that rebuilds what a power cut can leave on disk. your code writes to a fake disk that records every step. then it replays the recording, stops at every point, and tries what could have survived: this write lost, that one cut off after three bytes, that rename never made it.

it was good at breaking code that saves things. it had never tried breaking code that repairs things.

## a deposit

the balance is 100. before touching it, we write the deposit to a log and sync it. only then do we tell the user it is saved.

if the power goes, recovery reads the log and finishes the job. stripped down, it is four steps:

```go
d.WriteAt("balance", 0, []byte{balance + logged}) // 100 + 10
d.Sync("balance")
d.WriteAt("log", 0, []byte{0}) // done, clear the log
d.Sync("log")
```

i crashed the deposit at every point, ran recovery once each time, and checked the balance. it was right every time.

that is where i would normally stop. it looks tested.

## crash the repair

then i ran recovery on the recording disk as well, crashed that at every point, and ran it again on whatever was left.

```
balance is 120 after promises ["open"]
```

one deposit of 10 turned 100 into 120.

look at the gap between the first step and the last. the new balance is on disk and the log has not been cleared. crash there, and the next recovery finds a log that still says "add 10" and a balance that already has it. so it adds 10 again.

no step is wrong. the order is not wrong either. swap them and clear the log first, and a crash in the gap loses the deposit instead.

## the fix is one word in the log

the log said **add 10**. make it say **set to 110**.

```go
d.WriteAt("balance", 0, []byte{logged}) // 110
```

run that once and you get 110. run it five times and you still get 110. it does not matter where recovery dies, because doing it again changes nothing. tornstate checked 56 states and found nothing wrong.

"set to 110" only works here because one deposit is being recovered at a time. with many changes in the log you need another way to know what has already been applied. databases often store the number of the last applied log record next to the data, in the same write, and skip anything older.

the question is the same either way: **what happens if this runs twice?**

## why the first test missed it

running recovery once, all the way through, tests the one case where recovery was lucky.

"add 10" and "set to 110" give the same answer if they run exactly once. every test that runs them once will pass both. the difference only shows up on the second run, and the second run only happens after a crash nobody planned for.

so if you have recovery code, a cheap first test needs no library at all. run it, stop it after each step, run it again, and compare.

## what this does not show

- it is a model of a disk, not a disk. passing means no state it tried was broken.
- it crashes recovery once. a crash during the second recovery is not covered.
- it assumes a torn write keeps its first bytes. real drives can do stranger things.
- your code has to write to the fake disk. there is no adapter for real files yet.

[wal-crash](https://github.com/ahmed-hashim-pro/wal-crash) looks at the same kind of problem by watching a real program's system calls.

the code is at [github.com/theNeuralHorizon/tornstate](https://github.com/theNeuralHorizon/tornstate).
