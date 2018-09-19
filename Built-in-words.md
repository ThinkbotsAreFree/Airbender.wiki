### +
**syntax_** `num2 num1 +`

**description_** sums `num1` and `num2`.

**example**_ `2 3 + print` would print `5`.

### -
**syntax_** `num2 num1 -`.

**description_** Substracts `num2` from `num1`.

### *
**syntax_** `num2 num1 *`

**description_** Multiplies `num1` times `num2`.

### /
**syntax_** `num2 num1 -`

**description_** Divides `num1` by `num2`.

### <
**syntax_** `num2 num1 <`

**description_** Yields `true` if `num1` is less than `num2`. Yields `false` otherwise.

### >
**syntax_** `num2 num1 >`

**description_** Yields `true` if `num1` is greater than `num2`. Yields `false` otherwise.

### <=
**syntax_** `num2 num1 <=`

**description_** Yields `true` if `num1` is less than or equal to `num2`. Yields `false` otherwise.

### >=
**syntax_** `num2 num1 >=`

**description_** Yields `true` if `num1` is greater than or equal to `num2`. Yields `false` otherwise.

### =
**syntax_** `op2 op1 =`

**description_** Yields `true` if `op1` is the same as `op2`. Yields `false` otherwise.

### <>
**syntax_** `op2 op1 <>`

**description_** Yields `true` if `op1` is not the same as `op2`. Yields `false` otherwise.

### &
**syntax_** `bool2 bool1 <>`

**description_** Yields `true` if both `bool1` and `bool2` are true. Yields `false` otherwise.

### |
**syntax_** `bool2 bool1 <>`

**description_** Yields `true` if either `bool1` or `bool2` is true. Yields `false` otherwise.

### !
**syntax_** `bool1 <>`

**description_** Yields `true` if `bool1` is false. Yields `false` otherwise.

### ..
**syntax_** `elem1 ..`

**description_** Duplicates the `element` on top of the stack.

### append
**syntax_** `struct1 elem1 append`

**description_** Inserts `elem1` at the end of the body of `struct1`.

`(a b) c append print` would print `(a b c)`.

### apply
**syntax_** `list1 prog1 apply`

**description_** Applies `prog1` to every element of `list1`.

`(a b c) (print) apply` would print `a`, and print `b`, and print `c`.

### beep
**syntax_** `beep`

**description_** Beeps.

### bend
**syntax_** `value1 name1 bend`

**description_** Assigns `value1` to the word `name1`.

### body
**syntax_** `struct1 body`

**description_** Yields the body of a structure.

`a(b) body print` would print `b`.

### built-in
**syntax_** `built-in`

**description_** Yields the list of built-in words and their Javascript source code.

### butfirst
**syntax_** `struct1 butfirst`

**description_** Removes the first element from the body of `struct1`.

`a(b c d) butfirst print` would print `a(c d)`.

### butlast
**syntax_** `struct1 butlast`

**description_** Removes the last element from the body of `struct1`.

`a(b c d) butlast print` would print `a(b c)`.

### butnth
**syntax_** `struct1 num1 butnth`

**description_** Removes the nth element from the body of `struct1`.

`a(b c d) 2 butnth print` would print `a(b d)`.

### cls
**syntax_** `cls`

**description_** Clears the terminal's screen.

### confirm
**syntax_** `text1 confirm`

**description_** Asks a yes/no question to the user. Yields `true` for "yes" or `false` for no.

`[Is everything ok?] confirm print` would print `Is everything ok? (y/n)`, and wait for the user to press Y or N. Then it would print `true` or `false`, depending on the user's choice.

### construct
**syntax_** `num1 elem1 construct`

**description_** Builds a head/body structure based on the head `elem1` and the number `num1` of elements to include in the body.

`a b c 3 x construct print` would print `x(a b c)`.

### depth

**syntax_**

**description_**

**example**_

### discard

**syntax_**

**description_**

**example**_

### do

**syntax_**

**description_**

**example**_

### do-in

**syntax_**

**description_**

**example**_

### edit

**syntax_**

**description_**

**example**_

### emit

**syntax_**

**description_**

**example**_

### emit-after

**syntax_**

**description_**

**example**_

### editor

**syntax_**

**description_**

**example**_

### filter

**syntax_**

**description_**

**example**_

### first

**syntax_**

**description_**

**example**_

### fresh-yin

**syntax_**

**description_**

**example**_

### head

**syntax_**

**description_**

**example**_

### hole

**syntax_**

**description_**

**example**_

### if

**syntax_**

**description_**

**example**_

### ife

**syntax_**

**description_**

**example**_

### input

**syntax_**

**description_**

**example**_

### input-password

**syntax_**

**description_**

**example**_

### insert

**syntax_**

**description_**

**example**_

### interpret

**syntax_**

**description_**

**example**_

### intersection

**syntax_**

**description_**

**example**_

### is

**syntax_**

**description_**

**example**_

### last

**syntax_**

**description_**

**example**_

### length

**syntax_**

**description_**

**example**_

### login

**syntax_**

**description_**

**example**_

### logout

**syntax_**

**description_**

**example**_

### map

**syntax_**

**description_**

**example**_

### match

**syntax_**

**description_**

**example**_

### nothing

**syntax_**

**description_**

**example**_

### nth

**syntax_**

**description_**

**example**_

### prepend

**syntax_**

**description_**

**example**_

### previous-yin

**syntax_**

**description_**

**example**_

### print

**syntax_**

**description_**

**example**_

### quote

**syntax_**

**description_**

**example**_

### range

**syntax_**

**description_**

**example**_

### reduce

**syntax_**

**description_**

**example**_

### repeat

**syntax_**

**description_**

**example**_

### send

**syntax_**

**description_**

**example**_

### sentence

**syntax_**

**description_**

**example**_

### source

**syntax_**

**description_**

**example**_

### step-limit

**syntax_**

**description_**

**example**_

### top

**syntax_**

**description_**

**example**_

### tree

**syntax_**

**description_**

**example**_

### union

**syntax_**

**description_**

**example**_

### unquote

**syntax_**

**description_**

**example**_

### unsentence

**syntax_**

**description_**

**example**_

### unwhirl

**syntax_**

**description_**

**example**_

### unword

**syntax_**

**description_**

**example**_

### user-defined

**syntax_**

**description_**

**example**_

### when

**syntax_**

**description_**

**example**_

### whirl

**syntax_**

**description_**

**example**_

### word

**syntax_**

**description_**

**example**_

### yang

**syntax_**

**description_**

**example**_

### yin

**syntax_**

**description_**

**example**_
