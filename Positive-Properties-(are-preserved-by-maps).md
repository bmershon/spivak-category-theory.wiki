In the context of structure preserving maps, *positive properties* of elements are preserved by these maps. Lawvere uses the examples of objects in a category which happen to be *endomaps*. Each object is a set with a map which takes elements of the set to other elements of that set.

What are *positive properties*?

By example:

- Accessibility of an element. Whether there exists some other element which "hits" the element under some endomap.
- Fixed-pointedness. Whether the endomap has as fixed point the element in question.
- Periodicity. If five applications of `alpha(x)` yields x, then the map preserves this such that `beta(f(x))` yields f(x).

A *negative property* would be something like:

-  `x` is not a fixed point under the endomap `alpha()` in the object `X` in the category of endomaps. It may be the case that a structure preserving map between X and some other object of the category of endomaps yields f(x) that *is* a fixed-point in some object Y.