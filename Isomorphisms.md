- A map _f_ A to B may have a _section_ _s_ satisfying `f(s(b)) = id(b)`.
- A map _f_ A to B may have a _retraction_ _r_ satisfying `r(f(a)) = id(a)`.

*The following diagram summarizes the general concepts associated with sections and retractions. A prototypical example is offered for the "choice problem"; the example emphasizes the relative size of sets A and B using the situation of choosing representatives (as in politics) for the districts people reside in.*

![Summary of sections and retractions.](https://github.com/bmershon/spivak-category-theory/raw/master/img/sections_and_retractions.png)

## Idempotent

An endomap _e_ is called *idempotent* if `e(e(t)) = t` for all t.

## Isomprhism

An *isomorphism* is a function *f* for which there exists both a section and a retraction. Since it is true that if *f* has both a retraction and a section, the two are the same, an isomorphism is really a function for which there is an inverse map. There is only one inverse, if it exists. Isomorphisms compose.