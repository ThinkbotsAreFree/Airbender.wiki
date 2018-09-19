### +
`num2 num1 +`

Sums `num1` and `num2`.

### -
`num2 num1 -`.

Substracts `num2` from `num1`.

### *
`num2 num1 *`

Multiplies `num1` times `num2`.

### /
`num2 num1 -`

Divides `num1` by `num2`.

### <
`num2 num1 <`

Yields `true` if `num1` is less than `num2`. Yields `false` otherwise.

### >
`num2 num1 >`

Yields `true` if `num1` is greater than `num2`. Yields `false` otherwise.

### <=
`num2 num1 <=`

Yields `true` if `num1` is less than or equal to `num2`. Yields `false` otherwise.

### >=
`num2 num1 >=`

Yields `true` if `num1` is greater than or equal to `num2`. Yields `false` otherwise.

### =
`op2 op1 =`

Yields `true` if `op1` is the same as `op2`. Yields `false` otherwise.

### <>
`op2 op1 <>`

Yields `true` if `op1` is not the same as `op2`. Yields `false` otherwise.

### &
`bool2 bool1 <>`

Yields `true` if both `bool1` and `bool2` are true. Yields `false` otherwise.

### |
`bool2 bool1 <>`

Yields `true` if either `bool1` or `bool2` is true. Yields `false` otherwise.

### !
`bool1 <>`

Yields `true` if `bool1` is false. Yields `false` otherwise.

### ..
`elem1 ..`

Duplicates the `element` on top of the stack.

### append
`struct1 elem1 append`

Inserts `elem1` at the end of the body of `struct1`.

`(a b) c append print` would print `(a b c)`.

### apply
`list1 prog1 apply`

Applies `prog1` to every element of `list1`.

`(a b c) (print) apply` would print `a`, and print `b`, and print `c`.

### beep
`beep`

Beeps.

### bend
`value1 name1 bend`

Assigns `value1` to the word `name1`.

### body
`struct1 body`

Yields the body of a structure.

`a(b) body print` would print `b`.

### built-in
`built-in`

Yields the list of built-in words and their Javascript source code.

### butfirst
`struct1 butfirst`

Removes the first element from the body of `struct1`.

`a(b c d) butfirst print` would print `a(c d)`.

### butlast
`struct1 butlast`

Removes the last element from the body of `struct1`.

`a(b c d) butlast print` would print `a(b c)`.

### butnth
`struct1 num1 butnth`

Removes the nth element from the body of `struct1`.

`a(b c d) 2 butnth print` would print `a(b d)`.

### cls
`cls`

Clears the terminal's screen.

### confirm
`text1 confirm`

Asks a yes/no question to the user. Yields `true` for "yes" or `false` for no.

`[Is everything ok?] confirm print` would print `Is everything ok? (y/n)`, and wait for the user to press Y or N. Then it would print `true` or `false`, depending on the user's choice.

### construct
`num1 elem1 construct`

Builds a head/body structure based on the head `elem1` and the number `num1` of elements to include in the body.

`a b c 3 x construct print` would print `x(a b c)`.

### depth
### discard
### do
### do-in
### edit
### emit
### emit-after
### editor
### filter
### first
### fresh-yin
### head
### hole
### if
### ife
### input
### input-password
### insert
### interpret
### intersection
### is
### last
### length
### login
### logout
### map
### match
### nothing
### nth
### prepend
### previous-yin
### print
### quote
### range
### reduce
### repeat
### send
### sentence
### source
### step-limit
### top
### tree
### union
### unquote
### unsentence
### unwhirl
### unword
### user-defined
### when
### whirl
### word
### yang
### yin