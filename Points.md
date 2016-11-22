See [terminal objects](https://github.com/bmershon/spivak-category-theory/wiki/Terminal-Objects).

## Point of an object

A point of an object is a map from a terminal object to the object in question.

## Points of objects in various categories

Here's some examples:

- In the category of **sets**, the points of a set (an object) are the elements of that set, since terminal objects in this category are maps from a singleton set to a particular set in the category.
- In the category of **endomaps**, the points are maps from the "dot with a loop" to fixed points (equilibrium states) in an object X (which has an endomap).
- In the category of **irreflexive graphs** (arrows, points, source(), target(), and no preferred loops), we know the terminal objects must look like a single arrow and a single point with the obvious source() and target() mappings. What would be a point of an object in the category of irreflexive graphs? (a map from a terminal object to some other object in the category)? The terminal object must be sent to an arrow that was actually a "loop": the source() and target() of the arrow are the same.