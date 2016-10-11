We can let a [binary relation](https://github.com/bmershon/spivak-category-theory/wiki/Equivalence-Relations#binary-relation) provide a notion of order within a set.

Let X be a set and R ⊆ S × S any subset.

## Preorder

If (s, s') ⊆ R, write s ⩽ s'. R is a *preorder* if for all s, s', s'' in S, we have:

* **Reflexivity**: s ⩽ s, and
* **Transitivity**: if s ⩽ s′ and s′ ⩽ s″, then s ⩽ s″.

## Partial order

Like a preorder, but an additional property of antisymmetry holds for any two elements in S:

* **Antisymmetry**: If s ⩽ s′ and s′ ⩽ s, then s = s′.

## Linear Order

Like a partial order, but the property of comparability holds for any two elements in S:

* **Comparability**: Either s ⩽ s′ or s′ ⩽ s.

## Graph Interpretation of orders

Let G be a graph.

* A *preorder* on the vertices arises by letting an arrow from a to b indicate a ⩽ b.
* If there are no loops in the graph, then there is a *partial order* on the vertices.
* If there is a path between any two vertices a and b in G, then there is a *linear order* on the vertices.

## Generated preorders

In the same way that every relation [generates an equivalence relation](https://github.com/bmershon/spivak-category-theory/wiki/Equivalence-Relations#generated-equivalence-relations) that is minimal in some sense, every relation generates a preorder.