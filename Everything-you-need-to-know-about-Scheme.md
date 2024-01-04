# Everything you need to know about Scheme

[![Lisp Cycles xkcd comic](https://imgs.xkcd.com/comics/lisp_cycles.png)](https://xkcd.com/297/)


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
that looks kind of weird, in Scheme and LIPS `+` `*` and `/` are functions.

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

## Variables definition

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

## function definition

```scheme
(define (square x) (* x x))
;; same as
(define square (lambda (x) (* x x))) ; variable and anonymous function
```

## Numbers

Scheme and LIPS define 4 number data types:

* Integers (in LIPS they are big ints).
* Rational (fractions).
* Real (created using JavaScript basic numbers that are floats).
* Complex number (extension of real numbers with imaginary part that `(sqrt -1)`)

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

Complex numbers can have mixed real and imaginary part (at least in LIPS):

```scheme
(list 10+0.5i 1/2+0.5i 0.5+1/2i)
;; ==> (10+0.5i 1/2+0.5i 0.5+1/2i)
```

The will be coerced when doing operation on them.

## Conditionals

```scheme
(let ((x 10))
  (if (< x 100)
      (display "true")
      (display "false")))
```

With if you can have only one expression when value is true or false. If you want more expressions you can use begin:

```scheme
(let ((x 10))
  (if (< x 100)
      (begin
         (display "true")
         (newline))))
```

## Loops

In latest specification there is `do` macro that can create loops:

```scheme
(do ((i 1 (+ i 1))
     (result '() (cons i result)))
    ((> i 10) result)
  (display i)
  (newline))
```

Macro do create new variables like let but 3rd element if the variable list is increment expression. So first variable is `i` that is incremented using `(+ i 1)` second is list construction using `cons`.
Second value in do macro is test and result of do expression. So what this will do is to print all numbers from 1 to 10 and return list in reverse order. To get list in order you can use `(reverse result)`.

In old spec of Scheme the only way to create loops was to do recursion (one feature of Scheme is that according to spec it need to optimize so called tail calls that allow to create infinite loops that don't consume the stack and overflow, LIPS don't have TCO - tail call optimization).

Below are few examples of creating loops using recursive process:

```scheme
(letrec ((loop (lambda (x)
                   (if (> x 1)
                       (* x (loop (- x 1)))
                       1))))
    (loop 10))

;; ==> 3628800
(let loop ((x 10))
  (if (> x 1)
      (* x (loop (- x 1)))
      1))
;; ==> 3628800

(define (! x)
  (if (> x 1)
      (* x (! (- x 1)))
      1))
(! 10)
;; ==> 3628800
```

To make Scheme optimize the recursive expressions you need to use recursive call as last value.

```scheme
(define (! x)
  (let loop ((x x) (result 1))
    (if (> x 1)
        (loop (- x 1) (* x result))
        result)))

(! 100)
;; ==> 93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
```

It work in this way, when using normal recursion if call inner function (same function) and you want until the function finishes but that function call another function, so you keep waiting until last function is executed and function calls are using stack to save the state. By using variable as our state (result variable) we don't longer need the stack and wait and last function call don't need to return it can get back directly at the starting point. This is done by the Scheme system automatically.

With this function if Scheme implement TCO you can even execute `(! 10000)` (it don't work in LIPS yet).

## Lisp macros

One of the macros you can use in some Scheme implementations (including LIPS) are lisp macros:
```scheme
(define-macro (when test . body)
   `(if ,test
        (begin
           ,@body)))

(let ((x 10))
  (when (< x 100)
     (display "x")
     (newline)))
```

Macros allow to create new constructs, here new `when` special kind of operator that would be impossible to create using functions.

Symbol `` ` `` is special kind of quote/escape similar to `'`, but inside you can unescape using `,` or `,@`. First just inject the value into the quoted list, second will remove surrounding parenthesis.

## Hygienic macros

One problem with like `with` created as lisp macro, is that inside macro there are `if` and `begin` names, that are used directly and it will break when user will define variables named like that, which make happen more often then you think in scheme.

```scheme
(define-macro (unless test . body)
   `(if (not ,test)
        (begin
           ,@body)))

(let ((x 10) (not (lambda (x) x)))
  (unless #t
     (display "x")
     (newline)))
```

In Scheme they solved this problem by using hygienic macros. Base hygienic macros are those created by syntax-rules that use pattern language:

```scheme
(define-syntax unless
   (syntax-rules ()
      ((_ test body ...)
       (if (not test)
           (begin
              body ...)))))

(let ((x 10) (not (lambda (x) x)))
  (unless #t
     (display "nope")
     (newline)))

(let ((x 10) (not (lambda (x) x)))
  (unless #f
     (display "sure")
     (newline)))
```

Ellipsis is special symbol that is used with symbol in before it. `body ...` should be considered single symbol that will match empty list of any number of items. In above example, it will match list with two elements `((display "sure") (newline))`. that will be inserted into body, similar to `,@` in lisp macros.

## Streams

See [streams.scm](https://github.com/jcubic/lips/blob/master/examples/streams.scm)

## Continuations

Not yet implemented in LIPS.


## Scheme Language Specification

Scheme language is defined in RnRS specifications, latest is [R7RS](https://small.r7rs.org/attachment/r7rs.pdf). There are also Scheme extensions ([SRFI - Scheme Request For Implemtation](https://en.wikipedia.org/wiki/Scheme_Requests_for_Implementation)), that can be used with Scheme. Some Scheme implementation added those as libraries that you can use in the code.