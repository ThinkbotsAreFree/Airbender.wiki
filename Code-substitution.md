&nbsp;

In Airbender, there are no functions. Instead, you have a substitution mechanism that lets you replace the top of the yin stack with a combination of elements.

When the special `$()()` structure is pushed on the stack, the interpreter will perform substitution.

&nbsp;

### The first part of the substitution structure

The first part of the $ structure, between the first parentheses, is where you give a name to the elements which are currently on top of the stack.

For example, if the data stack is `25 33 64`, `$(foo bar baz)()` will name those 3 elements `foo` (for `64`), `bar` (for `33`) and `baz` (for `25`).

&nbsp;

### The second part of the substitution structure

The second part of the $ structure defines what should be pushed on the data stack. The names will be replaced by the previously named elements.

For example, `25 33 64 $(foo bar baz)(1 foo 2 bar 3 baz) yin print` would print `yin(1 64 2 33 3 25)`.

You can use it to do calculations, for example `25 33 64 $(foo bar baz)(baz bar - foo *) print` would print `512` (=64*(33-25)).

&nbsp;

### Saving substitutions in words

The `bend` word's purpose is to redefine the meaning of words. For example, `5 a bend` assigns the value `5` to the word `a`.

To save a substitution, **you need to quote it** in order to prevent it from executing. For example, to save the one you made earlier, you'd do:

`'$(foo bar baz)(baz bar - foo *) 'my-calc bend`

You would then use it like:

`25 33 64 my-calc print`

&nbsp;

### Common stack manipulation operators

It is trivial to implement them...

DUP *( a -- a a )* is `$(a)(a a)`

DROP *( a -- )* is `$(a)()`

SWAP *( a b -- b a )* is `$(a b)(a b)`

OVER *( a b -- a b a )* is `$(a b)(b a b)`

ROT *( a b c -- b c a )* is `$(a b c)(b a c)`

*...etc.*

&nbsp;

***

Next, [Built-in vocabulary](https://github.com/ThinkbotsAreFree/Airbender/wiki/Built-in-vocabulary).