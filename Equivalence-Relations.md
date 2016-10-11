## Binary Relation

Let X be a set and R ⊆ X × X any subset. R is a binary relation; it is a collection of ordered pairs.

## Equivalence relation

* **Reflexivity**: (x, x) ∈ R;
* **Symmetry**: (x, y) ∈ R if and only if (y, x) ∈ R;
* **Transitivity**: If (x, y) ∈ R and (y, z) ∈ R, then (x, z) ∈ R.

## Generated equivalence relations

One can take a relation R that is not an equivalence relation and add structure to it in the most compact way such that it becomes an equivalence relation. This is necessary if one wants to use R to create equivalence classes.

Let X be a set and R ⊆ X × X any subset. There exists a relation S ⊆ X × X such that

* S is an equivalence relation;
* R ⊆ S;
* for any equivalence relation S′ such that R ⊆ S′, we have S ⊆ S′.

S is the generated equivalence relation. It is the "smallest" equivalence relation containing R. In other words, S is the most compact way to add the structure necessary to R in order for it to be an equivalence relation.

Proof sketch:

Intersect all equivalence relations which contain R. The intersection operation ensures reflexivity, symmetry, and transitivity hold while also being the "smallest" such equivalence relation. Structure that is not needed is left out by the intersection.