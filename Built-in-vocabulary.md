
&nbsp;

### +
**syntax_** `num2 num1 +`

**description_** sums `num1` and `num2`.

`2 3 + print` would print `5`.

&nbsp;

### -
**syntax_** `num2 num1 -`.

**description_** substracts `num2` from `num1`.

`2 5 - print` would print `3`.

&nbsp;

### *
**syntax_** `num2 num1 *`

**description_** multiplies `num1` times `num2`.

`2 2 * print` would print `4`.

&nbsp;

### /
**syntax_** `num2 num1 -`

**description_** divides `num1` by `num2`.

`16 23 / print` would print `1.4375`.

&nbsp;

### <
**syntax_** `num2 num1 <`

**description_** yields `true` if `num1` is less than `num2`. yields `false` otherwise.

&nbsp;

### >
**syntax_** `num2 num1 >`

**description_** yields `true` if `num1` is greater than `num2`. yields `false` otherwise.

&nbsp;

### <=
**syntax_** `num2 num1 <=`

**description_** yields `true` if `num1` is less than or equal to `num2`. yields `false` otherwise.

&nbsp;

### >=
**syntax_** `num2 num1 >=`

**description_** yields `true` if `num1` is greater than or equal to `num2`. yields `false` otherwise.

&nbsp;

### =
**syntax_** `elem2 elem1 =`

**description_** yields `true` if `op1` is the same as `op2`. yields `false` otherwise.

&nbsp;

### <>
**syntax_** `elem2 elem1 <>`

**description_** yields `true` if `op1` is not the same as `op2`. yields `false` otherwise.

&nbsp;

### &
**syntax_** `bool2 bool1 <>`

**description_** yields `true` if both `bool1` and `bool2` are true. yields `false` otherwise.

&nbsp;

### |
**syntax_** `bool2 bool1 <>`

**description_** yields `true` if either `bool1` or `bool2` is true. yields `false` otherwise.

&nbsp;

### !
**syntax_** `bool1 <>`

**description_** yields `true` if `bool1` is false. yields `false` otherwise.

&nbsp;

### :
**syntax_** `elem1 :`

**description_** duplicates the element `elem1` on top of the stack.

&nbsp;

### append
**syntax_** `struct1 elem1 append`

**description_** inserts `elem1` at the end of the body of `struct1`.

`(a b) c append print` would print `(a b c)`.

&nbsp;

### apply
**syntax_** `struct1 prog1 apply`

**description_** applies `prog1` to every element of `struct1`.

`(a b c) (print) apply` would print `a`, and print `b`, and print `c`.

&nbsp;

### beep
**syntax_** `beep`

**description_** beeps.

&nbsp;

### bend
**syntax_** `elem1 word1 bend`

**description_** assigns the value `elem1` to the word `word1`.

&nbsp;

### body
**syntax_** `struct1 body`

**description_** yields the body of a structure.

`a(b) body print` would print `b`.

&nbsp;

### built-in
**syntax_** `built-in`

**description_** yields the list of built-in words and their javascript source code.

&nbsp;

### butfirst
**syntax_** `struct1 butfirst`

**description_** removes the first element from the body of `struct1`.

`a(b c d) butfirst print` would print `a(c d)`.

&nbsp;

### butlast
**syntax_** `struct1 butlast`

**description_** removes the last element from the body of `struct1`.

`a(b c d) butlast print` would print `a(b c)`.

&nbsp;

### butnth
**syntax_** `struct1 num1 butnth`

**description_** removes the nth element from the body of `struct1`.

`a(b c d) 2 butnth print` would print `a(b d)`.

&nbsp;

### cls
**syntax_** `cls`

**description_** clears the terminal's screen.

&nbsp;

### confirm
**syntax_** `text1 confirm`

**description_** asks a yes/no question to the user. yields `true` for "yes" or `false` for no.

`[is everything ok?] confirm print` would print `is everything ok? (y/n)`, and wait for the user to press y or n. then it would print `true` or `false`, depending on the user's choice.

&nbsp;

### construct
**syntax_** `num1 elem1 construct`

**description_** builds a head/body structure based on the head `elem1` and the number `num1` of elements to include in the body.

`a b c 3 x construct print` would print `x(a b c)`.

&nbsp;

### depth
**syntax_** `elem1 depth`

**description_** yields the depth of `elem1`.

`a(b)(c) depth print` would print `2`.

&nbsp;

### discard
**syntax_** `elem1 discard`

**description_** pops `elem1` and does nothing.

`a b discard print` would print `a`.

&nbsp;

### do
**syntax_** `prog1 do`

**description_** executes `prog1`.

`x(ok print) do` would print `ok`.

&nbsp;

### do-in
**syntax_** `prog1 do-in`

**description_** executes `prog1` inside its body.

`x(2 2 +) do-in print` would print `x(4)`.

&nbsp;

### edit
**syntax_** `elem1 edit`

**description_** loads `elem1` in the editor and shows the editor.

&nbsp;

### editor
**syntax_** `editor`

**description_** yields the content of the editor.

&nbsp;

### emit
**syntax_** `elem1 word1 emit`

**description_** emits an event named `word1` with `elem1` as data.

&nbsp;

### emit-after
**syntax_** `elem1 word1 num1 emit-after`

**description_** after `num1` ms, emits an event named `word1` with `elem1` as data.

&nbsp;

### file
**syntax_** `struct1 word1 file`

**description_** creates a file named `word1` containing a string representation of `struct1`.

`[one two three] test.txt file` would create a file named `test.txt` containing `one two three`, ready to download.

&nbsp;

### filter
**syntax_** `struct1 prog1 filter`

**description_** keeps only elements of `struct1` for which `prog1` yields `true`.

`x(1 2 3 4 5 6) (4 >) filter print` would print `x(1 2 3)`.

&nbsp;

### first
**syntax_** `struct1 first`

**description_** yields the first element of the body of `struct1`.

`a(b c d) first print` would print `b`.

&nbsp;

### fresh-yin
**syntax_** `fresh-yin`

**description_** save the current data stack, and replace it with a new empty data stack.

&nbsp;

### head
**syntax_** `struct1 head`

**description_** yields the head of `struct1`.

`a(b) head print`  would print `a`.

&nbsp;

### hole
**syntax_** `hole`

**description_** yields an empty element.

&nbsp;

### if
**syntax_** `prog1 bool1 if`

**description_** executes `prog1` if `bool1` is true.

`(yes print) 4 3 < if` would print `yes`.

&nbsp;

### ife
**syntax_** `prog2 prog1 bool1 if`

**description_** executes `prog1` if `bool1` is true. executes `prog2` otherwise.

`(no) (yes) 4 3 > ife print` would print `no`.

&nbsp;

### input
**syntax_** `text1 input`

**description_** prints `text1`, prompts the user for input, and yields the input.

`[what's your name] input [nice to meet you,] 2 sentence print` would print `what's your name`, would wait for user to input a username, and would print `nice to meet you, username`.

&nbsp;

### input-hidden
**syntax_** `text1 input-hidden`

**description_** prints `text1`, prompts the user for secret input, and yields the input. the characters the user types will be hidden.

`[choose a password] input-hidden 'pwd bend` would print `choose a password`, would wait for user to secretly input a password, and would store it in the word `pwd`.

&nbsp;

### insert
**syntax_** `struct1 num1 elem1 insert`

**description_** inserts `elem1` at position `num1` in the body of `struct1`.

`x(a b c d) 2 z insert print` would print `x(a z b c d)`.

&nbsp;

### interpret
**syntax_** `text1 interpret`

**description_** parses `text1` and executes the parsed program.

`[ok print] interpret` would print `ok`.

&nbsp;

### intersection
**syntax_** `struct2 struct1 intersection`

**description_** yields a structure which has the same head as `struct1`, and a body made of the intersection of the bodies of `struct1` and `struct2`.

`x(a b c d) y(c d e f) intersection print` would print `y(c d)`.

&nbsp;

### is
**syntax_** `struct1 is`

**description_** defines a new value for the program stack (yang) or the data stack (yin). `struct1` has to be `yin(content)` or `yang(content)`.

`yin(a b c) is` would replace the data stack with a new data stack containing `a`, `b` and `c`, leaving `c` on top of the stack.

&nbsp;

### last
**syntax_** `struct1 last`

**description_** yields the last element of the body of `struct1`.

`a(b c d) last print` would print `d`.

&nbsp;

### length
**syntax_** `elem1 length`

**description_** yields the number of characters of `elem1` if `elem1` is an atom. yields the number of elements in the body of `elem1` if `elem1` is a structure.

`abcd length print a(b c d) length print` would print `4` and would print `3`.

&nbsp;

### login
**syntax_** `word1 login`

**description_** logs in to the airbender communication channel, with `word1` as agent name.

`foo login` would login as agent `foo`.

&nbsp;

### logout
**syntax_** `logout`

**description_** logs out from the airbender communication channel.

&nbsp;

### map
**syntax_** `struct1 prog1 map`

**description_** yields a structure which has the same head as `struct1`, and a body resulting of the application of `prog1` to every element of the body of `struct1`.

`x(1 2 3) (2 *) map print` would print `x(2 4 6)`.

&nbsp;

### match
**syntax_** `elem2 elem1 match`

**description_** performs code pattern matching on `elem2` with the pattern `elem1`. bends wildcards to the corresponding elements.

`a(b c(d) e) #h(b #two e) match two print` would assign `a` to the word `h`, would assign `c(d)` to the word `two`, and would print `c(d)`.

&nbsp;

### nothing
**syntax_** `nothing`

**description_**

&nbsp;

### nth
**syntax_** `struct1 num1 nth`

**description_** yields the element number `num1` of the body of `struct1`.

`a(b c d) 2 nth print` would print `c`.

&nbsp;

### prepend
**syntax_** `struct1 elem1 prepend`

**description_** inserts `elem1` at the beginning of the body of `struct1`.

`(b c) a prepend print` would print `(a b c)`.

&nbsp;

### previous-yin
**syntax_** `previous-yin`

**description_** restores the data stack to what it was before `fresh-yin`.

&nbsp;

### print
**syntax_** `elem1 print`

**description_** prints `elem1` to the terminal.

`ok print` would print `ok`.

&nbsp;

### quote
**syntax_** `elem1 quote`

**description_** yields a quoted version of `elem1`.

`a quote print` would print `'a`.

&nbsp;

### range
**syntax_** `num3 num2 num1 range`

**description_** yields a list of number ranging from `num1` to `num2`, with step `num3`.

`2 8 0 range print` would print `(0 2 4 6 8)`

&nbsp;

### reduce
**syntax_** `struct1 prog1 reduce`

**description_** reduces the body of `struct1` to one single element by applying `prog1` to its members.

`x(1 2 3 4) (+) reduce print` would print `x(10)`.

&nbsp;

### repeat
**syntax_** `elem1 num1 repeat`

**description_** creates `num1` instances of `elem1`, and makes them the next elements of the program stack.

`a b c 'print 3 repeat` would print `c`, and would print `b`, and would print `a`.

&nbsp;

### send
**syntax_** `elem1 send`

**description_** sends `elem1` to every online airbender instance.

&nbsp;

### sentence
**syntax_** `num1 sentence`

**description_** pops `num1` elements and yield a text made of space-separated string representations of these elements.

`one two three 3 sentence print` would print `three two one`.

&nbsp;

### source
**syntax_** `word1 source`

**description_** yields the value of `word1`.

`5 a bend 'a source print` would print `5`.

&nbsp;

### step-limit
**syntax_** `num1 step-limit`

**description_** defines a new maximum step count for the interpreter, to prevent infinite loop. defaults to 999.

&nbsp;

### top
**syntax_** `elem1 top`

**description_** yields the head of the head of the head... (etc.) of `elem1`.

`a(b)(c)(d)(e)(f) top print` would print `a`.

&nbsp;

### tree
**syntax_** `elem1 tree`

**description_** hides the editor and shows instead a tree representation of `elem1`.

&nbsp;

### union
**syntax_** `struct2 struct1 union`

**description_** yields a structure which has the same head as `struct1`, and a body made of the union of the bodies of `struct1` and `struct2`.

`x(a b c d) y(c d e f) union print` would print `y(c d e f a b)`.

&nbsp;

### unquote
**syntax_** `elem1 unquote`

**description_** yields an unquoted version of `elem1`.

`''a unquote print` would print `a`.

&nbsp;

### unsentence
**syntax_** `text1 unsentence`

**description_** splits a text on space characters.

`[one two three] unsentence print print print` would print `one`, and would print `two`, and would print `three`.

&nbsp;

### unwhirl
**syntax_** `struct1 unwhirl`

**description_** undo every whirl defined with `struct1` as pattern.

&nbsp;

### unword
**syntax_** `word1 unword`

**description_** splits `word1` in characters.

`abc unword print print print` would print `a`, and would print `b`, and would print `c`.

&nbsp;

### user-defined
**syntax_** `user-defined`

**description_** yields the list of user-defined words and their value.

&nbsp;

### when
**syntax_** `prog1 word1 when`

**description_** creates a listener to the event named `word1`, so `prog1` is executed whenever this event happens.

`(click print) button when` would print `click` whenever the central airbender button is clicked.

&nbsp;

### whirl
**syntax_** `struct2 struct1 whirl`

**description_** creates a whirl with `struct1` as pattern and `struct2` as template.

`(x print) (a #x b) whirl a 5 b` would print `5`.

&nbsp;

### word
**syntax_** `num1 word`

**description_** concatenates `num1` words and yields the resulting word.

`ab cd ef 3 word print` would print `efcdab`.

&nbsp;

### yang
**syntax_** `yang`

**description_** yields the program stack.

&nbsp;

### yin
**syntax_** `yin`

**description_** yields the data stack.

&nbsp;

&nbsp;


