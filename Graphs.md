## Graph

A graph can be specified as a bag of sets:

* **V** is a set of vertices.
* **A** is a set of arrows (edges, with direction).
* *source* is a function (a: A): V which takes an arrow and returns its source.
* *target* is a function (a: A): V which takes an arrow and returns its target.

The reason for the use of source and target functions is that this allows us to avoid storing ordered pairs as a means for encoding arrow direction. An arrow is just *f* or *g* rather than (a, b) or (d, c). We decode arrows with *source* and *target*.

*A graph G can be described with two tables.*
![screen shot 2016-10-09 at 3 30 21 pm](https://cloud.githubusercontent.com/assets/3190945/19223783/571df526-8e35-11e6-930f-5a8c064a431b.png)

## Degenerate and special graphs

### Discrete graph (completely unconnected)

With arrows A = ∅, there is a unique function !: A → V, so we have (V, ∅, !, !).

### Indiscrete graph (all connected)
Take a set **V** of vertices. Let **A** be `V x V`. Let *source* and *target* be projections. That is, instead of naming an arrow *f*, it is named (x1, x9), for example, and `source((x1, x9)) yields x1`.

Each vertex is connected to every other vertex backwards and forwards because (a, b) and (b, a) are both in `V x V`. Also, (a, a) is in `V x V`, so each vertex has an arrow from itself to itself.

### Me graph

Every vertex has an arrow from itself to itself and no other arrows.