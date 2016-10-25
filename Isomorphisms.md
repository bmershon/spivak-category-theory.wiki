## Retraction ("Determination problem")

> How do _determine_ a way to get back after I've gone (with *f*)?

```
let f = (a: A) => B
```

A *retraction* for f is a map r from B to A:

```
let r = (b: B) => A
```

for which

```
r(f(a)) yields a for all A in A
```

## Section ("Choice problem")

> How do I _choose_ a way to leave so I can come back (by *f*).

A *section* is a map s from B to A for which

```
f(s(b)) yields b for all b in B
```
