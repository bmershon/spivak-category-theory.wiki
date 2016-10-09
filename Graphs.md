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

### Chain Graph

n arrows and n+1 vertices.

### Singularity Graph

n arrows and n+1 vertices, where n = 0.

### Timeline Graph

Let [ℕ] = (ℕ, ℕ, n ↦n, n ↦ n + 1) be the graph depicted:

![screen shot 2016-10-09 at 4 08 15 pm](https://cloud.githubusercontent.com/assets/3190945/19224056/9ccd119c-8e3a-11e6-8f82-5b70819f4c46.png)

We have timestamps and unit intervals (quanta) of time between them.

## Products of Graphs

Fun example using the timeline graph (with unit steps in time):

Start with a graph G:

![screen shot 2016-10-09 at 4 09 52 pm](https://cloud.githubusercontent.com/assets/3190945/19224063/d476ff22-8e3a-11e6-8260-b0230a7edc81.png)

Then use the timeline graph to introduce the notion of *time* (whoah):

![screen shot 2016-10-09 at 4 08 15 pm](https://cloud.githubusercontent.com/assets/3190945/19224056/9ccd119c-8e3a-11e6-8f82-5b70819f4c46.png)

Let T(G) = (V × ℕ, A × ℕ, src′, tgt′) be a new graph, where for a ∈ A and n ∈ ℕ, we have src′(a, n) ≔ (src(a), n) and tgt′(a, n) = (tgt(a), n + 1).

We get the following:

![screen shot 2016-10-09 at 4 07 25 pm](https://cloud.githubusercontent.com/assets/3190945/19224051/7b6986a2-8e3a-11e6-9690-13bcfde7b377.png)

One interpretation of this product is that one can stay at state a (an arrow emanates from a and comes back to itself). Or, one can move to state b. With the introduction of time brought by taking the product [ℕ] × G, we have the notion of staying at a while time progresses and then at some quantum timestamp, moving to state b for the rest of time.

Given this interpretation, one might imagine states which permit jumping back and forth as time progresses: states with an *undo* operation that can take place at any given time, and and unlimited amount of times...

![screen shot 2016-10-09 at 4 16 21 pm](https://cloud.githubusercontent.com/assets/3190945/19224095/bd4810ec-8e3b-11e6-835b-9aa8e75b9880.png)

The above graph is created by changing the "one way" G in the preceding example to the following:

![screen shot 2016-10-09 at 4 18 22 pm](https://cloud.githubusercontent.com/assets/3190945/19224097/048382ac-8e3c-11e6-8945-130b5c412dc7.png)

One can move from a to b and back again, as well as stay at either state.

## Features of source and target functions

### Equalizer

There is an equalizer of *source* and *target*: the set of loops within the graph, where a loop is an arrow that emanates from and points to the same vertex.

### Coequalizer 

When we think [coequalizer](https://github.com/bmershon/spivak-category-theory/wiki/Coequalizer), we should think quotients and *classes*.

The coequalizer of *source* and *target* is the set of connected components in graph G.
