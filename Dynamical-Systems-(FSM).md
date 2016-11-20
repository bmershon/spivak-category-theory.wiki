An endomap interpreted as a *dynamical system* (or finite state machine) can be studied by forming maps from an object in the category of endomaps to the dynamical system in question.

## Probing

### Using the Successor Object (in category of endomaps)

This object is an instrument with which we can study each element of an object of the category of endomaps.

Take a simple object in the category of endomaps: The set of natural numbers with the successor map:

```
sigma(n) => n + 1
```

The element 0 is preceded by no other element: no arrow is incident to the element 0. The element 0 has no [positive properties](https://github.com/bmershon/spivak-category-theory/wiki/Positive-Properties-(are-preserved-by-maps)). This lack of positive properties allows a map between objects of the category of endomaps to take zero to any element in some other object, while still preserving structure.

It can be shown by induction that each mapping under `f()` of an element `n` in the "natural-number-successor-map" object must map to the corresponding element in the probed object such that the probed object's endomap, applied n times to `f(0)` must satisfy: 

```
f(n) == beta(beta(beta(... f(0)...))
```

where `beta()` is the endomap of the object we in the category of endomaps that we are studying. Choosing where 0 in the probe (test) object is sent fully determines where the other natural numbers are sent under `f()`.

### Using a cycle of length N

Factoring maps from the successor object through a cycle of length N lets us test elements of the object of the category of endomaps that we are studying for periodicity of N.

### More "instruments" for studying objects in the category of endomaps

- Two dots: male goes to female, which goes to itself. There is a gender map which can be used to study the "genders" of elements of some object `X` in the category of endomaps, where X may be the set of all people with its endomap the `motherOf()` function.
- Stability: like the successor object, except zero goes to itself, 1 goes to 0, 2 goes to 1, 3 goes to 2,... and infinity goes to itself. This category lets us probe a dynamical system (again, an object in the category of endomaps!) for elements (states) which will eventaully lead to rest states after a certain number of discrete time steps.
- An object with only one element. Used for pointing.
- An object with two elements. Used to answer yes/no questions, or two take pairs of points in an object under study. Also used to negate a property, or to exchange roles of points in a pair (tuple).