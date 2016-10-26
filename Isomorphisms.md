*Motivating diagram:*

![Summary of sections and retractions.](https://github.com/bmershon/spivak-category-theory/raw/master/img/sections_and_retractions.png)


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

### Prototypical example

Given a map *f*:

```
let f = (c: Citizen) => District
```

which gives the district in which a citizen resides. Now also announce a map *s*:

```
let s = (d: District) => a: Citizen
```

which gives the representative for a given district. We assume that the representative of a district is a citizen who resides in that district. The map *s* is referred to as a *section* since `f(s(d)) = d` for all d. The choice of a *section* mapping presents as an example of the _Choice problem_.

**Fun fact:** If a section exists for a map *f* from A to B, then for any other T and a map *y* from T to B, there is a map *x* from T to A for which `f(x(t)) = y(t)`. Why? Imagine taking the composite of *s* following _y_.


A *section* is a map s from B to A for which

```
f(s(b)) yields b for all b in B
```

## Idempotent

An endomap _e_ is called *idempotent* if `e(e(t)) = t` for all t.

## Isomprhism

An *isomorphism* is a function *f* for which there exists both a section and a retraction. Since it is true that if *f* has both a retraction and a section, the two are the same, an isomorphism is really a function for which there is an inverse map. There is only one inverse, if it exists. Isomorphisms compose.