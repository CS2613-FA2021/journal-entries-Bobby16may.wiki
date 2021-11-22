# Racket
## Introduction
Racket is a General Purpose language in the LISP family that supports a variety of paradigms and features. 

## Syntax

Racket is different from many languages we see today in that its syntax is procedure-first. This means that in order to compute addition, first comes the symbol for this function, then the numbers to be added together.
### "1+1" vs "+ 1 1". These operations are nested in parentheses in order to clarify the order of operations, similar to mathematics on paper. This is in stark contrast to something like Python, which relies on spacing in order to enclose blocks of code.

Comments are denoted by 
### ; Semicolons
or 
### #|
### Blocks Like This!
### |#

This follows to all operations performed in the language, from simple mathematics, to function calls, to definitions. Functions without an associative property 

## Features and Libraries

As a language with roots in the 1950s, Racket has access to many libraries, implementing a wide range of features. Some improve or implement functionality already in the language, such as Heresy or Slideshow. Others implement features of other languages in some sense, such as the Racket Foreign Interface, allowing access to libraries typically used in C. Racket is highly extensible, and with some clever work, can implement nearly any known paradigm a user could wish for; it may not be object ORIENTED, but you can definitely objectify.

## Advantages/Disadvantages

Racket has advantages in the use of its lists and maps, which are simple to understand in comparison to more complex structures used in some other languages. Lambda functions play a large part in implementing what would typically be a helper function on its own in another language. 

Readability is...very much up to the user. Strong commenting is a necessity, and spacing is needed in order to keep structure straight, as a misplaced parenthesis can throw functions into chaos. 

## Resources

[Learn X in Y Minutes](https://learnxinyminutes.com/docs/racket/)
[Racket-Lang.org](racket-lang.org)