# articles

Notes on things I built, broke on purpose and then fixed. Each one is about a real result from
code you can run yourself.

- [The fencing token was on the write. It still lost the money.](the-token-was-on-the-write.md)
  Why a well-known fix for expired locks can still lose an update.
  Code: [leaselie](https://github.com/theNeuralHorizon/leaselie)
- [Recovery is code that crashes too.](recovery-is-code-that-crashes-too.md)
  How one deposit gets added twice when the repair step dies halfway.
  Code: [tornstate](https://github.com/theNeuralHorizon/tornstate)
- [The safety check hid the bug.](the-safety-check-hid-the-bug.md)
  How a line added to be safe turned a broken timing into a believable number.
  Code: [whichwall](https://github.com/theNeuralHorizon/whichwall)

If something here is wrong, please open an issue.
