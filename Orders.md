We can let a [binary relation](https://github.com/bmershon/spivak-category-theory/wiki/Equivalence-Relations#binary-relation) provide a notion of order within a set.

Let X be a set and R ⊆ S × S any subset.

## Preorder

If (s, s') ⊆ R, write s ⩽ s'. R is a *preorder* if for all s, s', s'' in S, we have:

* **Reflexivity**: s ⩽ s, and
* **Transitivity**: if s ⩽ s′ and s′ ⩽ s″, then s ⩽ s″.

## Partial order

Like a preorder, but some elements can be "equal". An additional property holds for any two elements in S:

* **Antisymmetry**: If s ⩽ s′ and s′ ⩽ s, then s = s′.

## Linear Order

Like a partial order, but the property of comparability holds for any two elements in S:

* **Comparability**: Either s ⩽ s′ or s′ ⩽ s.






