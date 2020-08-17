## Lists

Base of any lisp language are lists, this is basic math expression:

```scheme
(+ 1 2 (* 3 5 (/ 1 2)))
```

This notation is used because everything in lisp is in fact function or macro.

So in other languages it would need to be:

```
+(1, 2, *(3, 5, /(1, 2)))
```
that looks kind of weird, in Scheme and LISP `+` `*` and `/` are functions.

if you call jus the function or try to print it you will see it:

```scheme
(display +)
;; ==> #<procedure>
```

In LIPS REPL (read eval print loop - live interpreter) you can call help to see the docs for that function.

```scheme
(help +)
(+ . numbers)

Sum all numbers passed as arguments. If single value is passed it will
return that value.
```

Getting back to lists, they are created from cons pairs:

```scheme
(cons 1 2)
;; => (1 . 2)
```
This will create pair. With pairs you can create any binary tree.

Everything after ; is a comment. LIPS that implement R7RS specification also support `#;` syntax that is inline comment, the commented out code is single expression after the `#;` sequence of characters.

To access the elements of the pair you use:

```scheme
(car (cons 1 2))
;; ==> 1
(cdr (cons 1 2))
;; ==> 2
```

```scheme
You you create list of cons cells like this:
```scheme
(cons 1 (cons 2 (cons 3 (cons 4 '()))))
;; ==> (1 . (2 . (3 . (4 . ()))))
```
this is abbreviated as: 

```scheme
(1 2 3 4)
```

The same can be created using:
```scheme
'(1 2 3 4)
;; or
(list 1 2 3 4)
```

First is quoting second is a list function. What's different can be seen in this example:

```scheme
'(1 (+ 2 3) 4)
;; ==> (1 (+ 2 3) 4)
(list 1 (+ 2 3) 4)
;; ==> (1 5 4)
```

Quote create literal list while list will evaluate it's arguments

### Variables definition

You can create global and local variables:

```scheme
(let ((x 10) (y 20))
  (+ x y))
```
let is special construct called a macro that create new local variables `x` and `y` and evaluate the expression.

To create global variable you use define:

```scheme
(define x 10)
(display x)
(newline)
```

This will define variable `x` and print it.

### function definition

```scheme
(define (square x) (* x x))
;; same as
(define square (lambda (x) (* x x))) ; variable and anonymous function
```

### Numbers

Scheme and LIPS define 4 number data types:

* Integers (in LIPS they are big ints).
* Rational (fractions).
* Real (created using JavaScript basic numbers that are floats).
* Complex number (extension of real numbers with imaginary part that `sqrt(-1)`)

```scheme
(list 100 1/100 10+10i 0.1)
;; ==> (100 1/100 10+10i 0.1)
```
This is basic syntax real numbers can use scientific notation same as big ints:

```scheme
(list 10e2 10e-2)
;; ==> (1000 0.1)
```

You can define fractions by calling `/` function.

```scheme
(/ 1 2)
;; ==> 1/2
```

to get real number you need to call:

```scheme
(exact->inexact (/ 1 2))
```

Complex numbers can have mixed real and imaginary part (at least in LISP):

```scheme
(list 10+0.5i 1/2+0.5i 0.5+1/2i)
;; ==> (10+0.5i 1/2+0.5i 0.5+1/2i)
```

The will be coerced when doing operation on them.