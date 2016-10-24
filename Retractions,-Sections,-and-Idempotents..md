## Retraction ("Determination problem")

```
let f = (a: A) => B
```

A *retraction* for f is a map r from B to A:

```
let r = (b: B) => A
```

for which

```
r(f(a)) yields a
```

## Section ("Choice problem")

A *section* is a map s from B to A for which

```
f(s(b)) = b
```
