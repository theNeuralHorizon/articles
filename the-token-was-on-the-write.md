# the fencing token was on the write. it still lost the money.

i wanted to know what a lock actually promises.

a lease says "this is yours for 10 seconds". it does not say what happens if your process stops for 15. garbage collection, a slow disk, a laptop lid. you wake up and carry on, because nothing told you time had passed.

so i wrote a small go library, leaselie. it takes two clients, freezes one of them before every step for longer than its lease, lets the other run, and checks the result. no real network, no sleeping, no luck involved.

the test is a bank balance. it starts at 100 and two clients each add 10. if both say "done", it has to be 120.

## the obvious version

```go
lease := n.Acquire("account", 10*time.Second)
balance, _ := strconv.Atoi(n.Read("balance"))
n.Write("balance", strconv.Itoa(balance+10))
n.Release(lease)
```

it broke on the third schedule. both clients read 100, both wrote 110, both reported success.

## check the clock first

next idea: look at the time just before writing, and give up if the lease has run out.

```go
if n.Now() >= lease.Expires {
	return errExpired
}
n.Write("balance", v)
```

this one feels right, and it broke on the fourth schedule. there is a gap between looking at the clock and writing. the pause goes in the gap. you can move the check closer, but it never reaches zero.

## put a number on it

the known answer is a fencing token. every lease gets a higher number than the last one, you send the number with your write, and the store refuses any number lower than one it has already seen.

```go
balance, _ := strconv.Atoi(n.Read("balance"))
err := n.WriteFenced("balance", strconv.Itoa(balance+10), lease.Token)
```

it is easy to stop here. here is what came back:

```
balance is 110, want 120
  A: acquire account at 0s, token 1
  A: paused until 10s
  B: acquire account at 10s, token 2
  B: read balance = "100"
  A: resumes
  A: read balance = "100"
  A: write balance = "110" with token 1
  A: release account, token 1
  B: write balance = "110" with token 2
  B: release account, token 2
```

read it slowly. B has token 2, but the store does not know that yet, because B has only done a plain read. so when A turns up late with token 1, the store has nothing newer to compare it with and lets it in. then B writes over it with a number worked out from the old balance.

the store did its job. nobody had told it about token 2.

## tell it earlier

the read has to carry the token too.

```go
text, err := n.ReadFenced("balance", lease.Token)
// ...
err = n.WriteFenced("balance", v, lease.Token)
```

now B's read is the moment the store learns about token 2. A comes back, gets refused, and reports an error instead of a success. it held in all 100 schedules, half of them with one client's clock set back as well.

a compare-and-set on the balance would close the same hole, since A's write would change the value B expects. i have not built that into the library yet.

the rule i kept: **the store can only refuse an old holder after it has heard from a new one.** so the new holder has to speak before it trusts anything it reads.

## the tests lied to me first

once everything was green i broke the library on purpose, five ways. two of the breaks went unnoticed.

one stopped the pause from moving the clock, which is the whole point of the tool. the other only ever paused the first client. the tests still passed, because a client that waits for the lease moves the clock anyway. a test where the other client never touches the lease now catches both.

if i had stopped at green, the pause could have broken later and no test would have said so.

## what this does not show

- it is a simulation. i have not run this against redis, etcd or a real database.
- there are two clients and one pause per schedule. a bug that needs three clients will get past it.
- the only clock jump it tries is one client's clock going back by the length of the pause.
- "held in all 100 schedules" means those 100. it is not a proof.

fencing tokens are not my idea. martin kleppmann's [how to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) explains the pause problem and the fix far better than i can.

the code is at [github.com/theNeuralHorizon/leaselie](https://github.com/theNeuralHorizon/leaselie). if you find a schedule it misses, i want to see it.
