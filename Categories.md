## Category

> Categories are generalized monoids.

* Set of Objects.
* Set of _morphisms_ between objects.

Such that the following *category laws hold*:

* There is an identity morphism for each object.
* There is a way to compose morphisms (*the composition formula*).

## Set (category of sets)

The objects are sets and the morphisms are functions. Composition is merely function composition.

## Fin (category of finite sets)

Same as **Set**, except the sets must be finite. A *subcategory* Fin ⊆ Set.

## Mon (category of [monoids](https://github.com/bmershon/spivak-category-theory/wiki/Monoids))

Unit and associativity hold as a category because they [must hold for monoids](https://github.com/bmershon/spivak-category-theory/wiki/Monoids#monoid).

## Grp (category of [groups](https://github.com/bmershon/spivak-category-theory/wiki/Groups))

## Non-examples (and how to fix them)

### A graph

_Not a category if we take the vertices of G to be objects and the arrows to be morphisms. The category laws for identity functions (unit) and composition do not hold._

![screen shot 2016-10-15 at 11 59 36 am](https://cloud.githubusercontent.com/assets/3190945/19412240/f9d17926-92ce-11e6-8a24-eba3790950fb.png)

_Adding a bunch of arrows ensures the category laws hold for G._ 

![screen shot 2016-10-15 at 11 59 43 am](https://cloud.githubusercontent.com/assets/3190945/19412245/2654b6a2-92cf-11e6-88b6-92902d69bd4d.png)

TODO (brooks): Add more examples.


## Alternate *visualization* of categories

*Spivak presents the following diagram.*

![screen shot 2016-10-16 at 1 53 47 pm](https://cloud.githubusercontent.com/assets/3190945/19420421/3723d6fa-93a8-11e6-834e-3962dcf2015f.png)

The diagram expresses the objects, arrows between objects, unit morphisms, and composition of morphisms required in the definition of a category.

* A set Ob(C).
* A set of homomorphisms of the category C.
* A function *ids* which gives, for any object in category C, the morphism in Hom<sub>C</sub> which serves as the unit morphism.
* "Accessor" functions *dom* and *cod* which return the object in the domain or codomain, respectively, of some homomorphism of C. 
* A function *comp* which gives a way to compose any two homomorphisms of C.

Note the use of a fiber product to define a pullback of Hom<sub>C</sub> and Hom<sub>C</sub> over the objects of category C. Naturally this operation is needed to define composition of morphisms.

## Monoid as a category

> A monoid is a category with one object.

And on a related note:

> A monoid homomorphism is just a functor between one-object categories.