
&nbsp;

### The only composite data type is...

Structures! Yes, there's only one way to structure data in Airbender.

A structure `a(b c d)` is made of a "head" and a "body". The head is `a`, and the body is `b c d`.

Note that there must be no space between the head `a` and the opening parenthesis of the body `(`. That's the only place where space matters, by the way.

Structures can nest, so you can have for instance `a(b c(d) e)`, where `c(d)` is a structure inside the body of another structure.

The head of a structure can be a structure. Wait. Let's see what it looks like.

The body of `a(b c)(d e)` is `d e`, and its head is `a(b c)`.

&nbsp;

### S-expressions in disguise

If you know a programming language of the Lisp family, you know what an s-exp is. Lispers usually consider that s-expressions are the most elegant syntax ever created, while non-lispers tend to scream and run away when they see them.

Airbender's structures are exactly like s-expression, but with the *car* before the opening parenthesis, and the *cdr* alone between parenthesis.

&nbsp;

| S-expression          | Airbender structure   |
| --------------------- | --------------------- |
| `a b c d`             | `a b c d`             |
| `(a b c d)`           | `a(b c d)`            |
| `(a b) c d`           | `a(b) c d`            |
| `((a b) c) d`         | `a(b)(c) d`           |
| `( ((a) (b)) (c) ) d` | `a()( b() )( c() ) d` |

&nbsp;

You can represent anything with s-expressions. Similarly, you can represent anything with Airbender's structures.

&nbsp;

***

Next, [Code substitution](https://github.com/ThinkbotsAreFree/Airbender/wiki/Code-substitution)