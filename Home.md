# *Under Construction*

An initial curriculum was formed from the [Stanford Category Theory Reading Guide](http://plato.stanford.edu/entries/category-theory/bib.html) as well as an [MIT OCW offering](http://ocw.mit.edu/courses/mathematics/18-s996-category-theory-for-scientists-spring-2013/Syllabus/).

The notes contained in this wiki (e.g., [Monoids](https://github.com/bmershon/spivak-category-theory/wiki/Monoids)) are designed to serve as a quick lookup and companion to the full text by Spivak; they are *not* meant to be read in isolation. When possible, *plain English* attempts at explication are favored, where rigor is left to the full text. It is often the case that a concept will be referred to later in the text and a quick reminder is needed of its earlier introduction. If anything, the notes should help one orient herself around the *territory* of the material to learn. At the very least, these notes reflected principal definitions I found myself wanting to stake down for later reference; they are breadcrumbs for my inevitable retreat into earlier parts of the texts (Lawvere and Spivak).  

Original diagrams (such as [this one](https://github.com/bmershon/spivak-category-theory/blob/master/img/sections_and_retractions.png)) can be identified by the included name of the author. Many thanks to Spivak for the numerous other diagrams that have been included here and there as a means to read quickly and not pause to recreate them. In the future, all diagrams will be drawn anew, because cribbing is bad, and drawing diagrams is fun (though time-consuming). For now, no [tikz](http://www.texample.net/tikz/).

Also note that I currently favor math-y expression written as functional programming expressions, since that approach works will with [GH-flavored markdown](https://guides.github.com/features/mastering-markdown/). That might not be a good idea, but for now I'm experimenting with just writing out:

```
f(alpha(x))
```

instead of

```
(f ○ α) (x).
```

It is also easier to manage a "flat" architecture of GitHub _wiki_ pages than to recreate a digested version of Spivak or Lawvere as a properly LaTeX-typeset document.

## Reading guide

My (Brooks) course so far (*italics* are TODO):

- Through Chapter 4 of Spivak, started 5.
- Switched to Lawvere.
- _Dip into [Evan Chen's Napkin Project](http://www.mit.edu/~evanchen/napkin.html) sporadically for things like Groups. Since sections are 15 pages or less, these sojourns don't tend to distract. They either pique curiosities or clarify how some ideas are related. I treat this resource like the OED: a quick, index, authoritative reference with particularly useful *see also* references._
- _Resume Spivak._
- _Pick through Awodey._

The pages contained in this wiki reflect the author's note taking in the process of moving through the readings.

## Textbooks

- (Primary, gentler introduction) [*Category Theory for the Sciences*](https://github.com/bmershon/category-theory/blob/master/reading/Category_Theory_for_the_Sciences_(MIT_Press)_Spivak.pdf) by David I. Spivak.
  - [Reading Guide](http://ocw.mit.edu/courses/mathematics/18-s996-category-theory-for-scientists-spring-2013/readings/) from David Spivak's 2013 MIT OCW offering.
  - [Amazon](https://www.amazon.com/Category-Theory-Sciences-MIT-Press/dp/0262028131).
  - [Free HTML version](http://category-theory.mitpress.mit.edu/toc.html#chap-4) (in Spivak's words, less fun).
  - ([*Old free Version*](https://github.com/bmershon/category-theory/blob/master/reading/Category_Theory_for_Scientists_(Old%20Version)_Spivak.pdf)).

- (Secondary, complement to Spivak) Conceptual Mathematics by William Lawvere and Stephen Schanuel. Really builds categorical thinking from the ground up, with a nod to philosophical implications.
  - [Amazon](https://www.amazon.com/Conceptual-Mathematics-First-Introduction-Categories/dp/052171916X).

- (Tertiary, more abstract companion to Spivak) [*Category Theory*](https://github.com/bmershon/category-theory/blob/master/reading/awodey-2006-category_theory.pdf) by Steve Awodey. 
  - [Amazon](https://www.amazon.com/Category-Theory-Oxford-Logic-Guides/dp/0199237182/ref=sr_1_2?s=books&ie=UTF8&qid=1474175915&sr=1-2&keywords=category+theory).

## Supplementary reading

- [Abstraction in Technical Computing](https://github.com/JeffBezanson/phdthesis/blob/master/main.pdf) by Jeff Bezanson. This is a PhD thesis revolving around the [Julia](https://en.wikipedia.org/wiki/Julia_(programming_language)) programming language.
- [Video](https://vimeo.com/12428370) of Spivak talking about databases interpreted as categories with [slides](https://github.com/bmershon/category-theory-resources/blob/master/reading/spivak-databases_are_categories.pdf).
- [Napkin Project](http://www.mit.edu/~evanchen/napkin.html) by Evan Chen. Chapters 23-25 (of the most recent draft) attempts to lay out important concepts in Category Theory (very quickly). Companion reader to Spivak. Perhaps most useful in orienting oneself within the territory before slowly engaging Spivak's presentation.