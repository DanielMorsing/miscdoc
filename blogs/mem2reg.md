---
title: Structs are just faster now!
date: 2026-11-18
by:
- Daniel Morsing
tags:
- technical
- compiler
summary: How a small optimization has far-reaching effects.
---

Take a look at this graph:

![graph](graph.png)

It shows that Go on the development branch is now, in general, 2.5% faster than last release. We'll get to where this graph is from, but for now, I want to talk about the dip.
How did it come about and how does it achieve its results?

## Some background

The Go compiler is a fairly standard ahead-of-time compiler. After typechecking, it transforms the typed abstract syntax tree into a single static-assignment (SSA) form. SSA is roughly analogous to a computers instructions, but each value is only produced once. In places where a value might change depending on control flow, we insert phi nodes at the points where the change 
would be visible to the rest of the function.

<!-- IS THIS HASHED SSA? CHECK FOR PROPER NAME-->
Some values are dependent on some larger state, beyond what is computed in a function. In Go, whenever we perform an operation that depends on memory, like dereferencing a pointer, we have that
value take a virtual memory operand. Conversely when we store through pointer, that operation returns a new virtual memory operand. We treat this memory operand as a single global variable,
which undergoes all the renaming and phi node machinery as other variables do.

The upshot of having unchanging values and strictly functional operations is that if an operations inputs are the same, its output is the same. Go takes advantage of this by doing
pattern matching. Inside the [source tree](https://go.googlesource.com/go/+/refs/heads/master/src/cmd/compile/internal/ssa/_gen/generic.rules), there's a little Lisp-like language that matches operations and their inputs, and replaces them with some rewritten form. For example:
```
// Don't Store zeros to cleared variables.
(Store {t} (OffPtr [o] p1) x mem:(Zero [n] p2 _))
	&& ssa.IsConstZero(x)
	&& o >= 0 && t.Size() + o <= n && ssa.IsSamePtr(p1, p2)
	=> mem
```
This is a very compact way of saying that the operation on the left of the `=>` (the store) is equivalent to the operation on the right (the memory before the store). Most of the rules
that we have are strength reductions, like replacing `x*4` with `x<<2`, but these memory rewrites are also possible and they allow for expressing some fairly complex optimizations.

If you're curious about what Go SSA looks like, I encourage you to try out the [`GOSSAFUNC` environment variable](https://go.dev/src/cmd/compile/internal/ssa/README#playing-with-ssa). Setting it to the name of a function will have the compiler
spit out an HTML page which shows not just the SSA form, but the various passes we do throughout compilation.

## mem2reg

While we can pattern match on memory operations, they can still impose limits on us. Having one memory operand live per function is very compact and lets us represent large changes in state in one transition. This is most apparent when the operation is a function call, which all take a memory value and returns a new one.
This functionally represents that the world can be entirely different when we return from it. Any values that were
loaded from memory have to be reloaded and any values that we derive from them will have to be recalculated. It would be advantageous to us if we can replace memory stores and loads with
static values. This is where `mem2reg` comes in.

`mem2reg` is a new pass in the Go compiler written by Junyang Shao. Instead of looking at the function as a chain of memory states, it looks at each individual variable, and considers the load
and stores that happen to it. If no address is taken on a struct or array, then this new, per-variable chain represents the same thing as our function-level memory state. A series of stores followed by a load can be replaced with just the last store, and the load be rewritten to use the variable that we stored.

## Sorting and JSON

So where does this help us the most? The compiler should have made most of these repeated loads and stores redundant via common subexpression elimination already, so there shouldn't be
much to work with.

The answer lies in the interaction between Go's register ABI and wide memory types. To make function calls as fast as possible, Go tries to pass structs as registers. 
```
type S struct {
	x int
	y int
}

func c(s S) S
```
In this example, a call to `c()` would pass the `x` and `y` fields in the registers `AX` and `BX` and would return them in the same registers. Avoiding the stack yields large performance gains,
especially if calls are frequent, like in a loop.

The problem comes when subsequent code forces the stack to be used. Take this code, paraphrased from the protobuf JSON tokenizer:

```
	tok, err := d.parseNext()
	if err != nil {
		return Token{}, err
	}

	switch tok.kind {
	case EOF:
		if len(d.openStack) != 0 ||
			d.lastToken.kind&scalar|ObjectClose|ArrayClose == 0 {
			return Token{}, ErrUnexpectedEOF
		}

	case Null:
		if !d.isValueNext() {
			return Token{}, d.newSyntaxError(tok.pos, unexpectedFmt, tok.RawString())
		}
    .... // SHORTENED
    }
    // Update d.lastToken only after validating token to be in the right sequence.
	d.lastToken = tok

	if d.lastToken.kind == comma {
		return d.Read()
	}
```
Here, `tok` is a struct that encodes a JSON token, with position, the kind and a slice to the raw input inside. When it is returned from `parseNext`, this happens in registers.
The calls inside the switch forces the `tok` struct to be realized on the stack, which means that every load from it now goes through memory.
Before `mem2reg` was implemented, these registers would be immediately spilled onto the stack and it would be handled as a struct. With `mem2reg` in place, these registers can be used directly and they are only spilled before each call.

This can have remarkable effects for some programs. In the above example, we found that it was ~57% faster in microbenchmarks that only tokenized booleans.

Another place where `mem2reg` really helps is in sorting. If we look at the inner insertion sort kernel:
```
func insertionSortCmpFunc[E any](data []E, a, b int, cmp func(a, b E) int) {
	for i := a + 1; i < b; i++ {
		for j := i; j > a && (cmp(data[j], data[j-1]) < 0); j-- {
			data[j], data[j-1] = data[j-1], data[j]
		}
	}
}
```
If `E` is a struct that is big enough to not fit into register, it will be passed into the compare function on the stack. Before `mem2reg`, we'd copy `data[j]` into a local variable on the stack,
then `data[j-1]` into a local variable, and then those 2 local variables into the proper position on the stack to be passed to the function.

This is redundant of course, but falls out treating the memory state as global. With `mem2reg`, the loads and writes to the stack are interleaved, using registers rather than the stack.

Again, in microbenchmarks we find it ~59% faster, when the compare function is relatively simple, where these copying overheads are significant.

## Benchmarking

So, how do we know that this speeds up workloads? Up until now I've been talking about microbenchmarks and they aren't representative most of the time.

The graph I showed at the start is from our [continuous benchmarking dashboard](https://perf.golang.org/dashboard/).

![dashboard](dashboard.png)

Go has a pretty substantial infrastructure to ensure that we don't cause regressions. For every commit, we perform a series of benchmarks, collected from a variety of sources.
They range in complexity from [checking Semantic Versioning](https://perf.golang.org/dashboard/?benchmark=CheckVersionRange&unit=&repository=go&branch=master&platform=all&days=30&end=2026-12-02T11%3A57), to [building the Typescript compiler](https://perf.golang.org/dashboard/?benchmark=GoBuildTsgo&unit=&repository=go&branch=master&platform=all&days=180&end=2026-12-02T11%3A57) to [running a full CockroachDB](https://perf.golang.org/dashboard/?benchmark=CockroachDBkv0&unit=&repository=go&branch=master&platform=all&days=60&end=2026-12-02T11%3A57).

Along with benchmarking the new version, we also benchmark a baseline of the most recent release. This might seem wasteful. You should be able to benchmark a baseline once and then
compare just the new result, but doing that extra run for each commit controls for machine effects. Since our benchmarks run on a pool of machines, if one of them were inexplicably
faster than others, we won't get tricked into thinking there is a significant result when there isn't. This also helps with maintaining continuity of results. If we upgrade our kernel or
some other system component, as long as it impacts the baseline and target the same amount, there shouldn't be any movement on the needle.

There is an argument that the `mem2reg` result is an outlier. Since it helps JSON and sorting the most, we could come to the conclusion that those workloads are overrepresented in our
benchmarks. It pains me to say, but I think JSON and sorting is a large part of what many software projects do.