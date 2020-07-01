# binary-trees

Consider the [current (June 2020) best Haskell version](https://benchmarksgame-team.pages.debian.net/benchmarksgame/program/binarytrees-ghc-6.html) (th #6 version).

**Note 1.** The `tailCheck` function is not really tail-recursive. Making it into one by manually building a (strict or lazy) zipper (a list of right branches seen) does not seem to improve performance. Maybe it may be worth trying to add a mutable array for the zipper given that we know the depth of the tree.

**Note 2.** The `par`/strategies magic I don't really understand but I think it could be worth trying `forkIO`: although we don't have a concurrent problem here — only a deterministic parallel one, so `par` is morally better — who knows about performance…

**Note 3.** Changing `check (make d)` into `check $! make d` seem to improve performance a little bit. Requires more careful checking. Maybe using `citerion`.

### TODO

1. Add `criterion`.

2. Try the mutable zipper idea from Note 2.


