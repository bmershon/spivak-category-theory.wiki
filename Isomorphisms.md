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
r(f(a)) yields a for all A in A
```

## Section ("Choice problem")

### Prototypical Example

Given a map *f*:

```
let f = (c: Citizen) => District
```

which gives the district in which a citizen resides. Now also announce a map *s*:

```
let s = (d: District) => a: Citizen
```

which gives the representative for a given district. We assume that the representative of a district is a citizen who resides in that district. The map *s* is referred to as a *section* since `f(s(d)) = d` for all d.


A *section* is a map s from B to A for which

```
f(s(b)) yields b for all b in B
```
