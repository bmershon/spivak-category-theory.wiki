## Graph

A graph can be specified as a bag of sets:

* **V** is a set of vertices.
* **A** is a set of arrows (edges, with direction).
* *source* is a function (a: A): V which takes an arrow and returns its source.
* *target* is a function (a: A): V which takes an arrow and returns its target.

The reason for the inclusion of source and target functions is that this allows us to avoid storing ordered pairs as a means for encoding arrow direction. An arrow is just *f* or *g* rather than (a, b) or (d, c). We decode arrows with *source* and *target*.
