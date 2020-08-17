## Lists

Base of any lisp language are lists, this is basic math expression:

```scheme
(+ 1 2 (* 3 5 (/ 1 2)))
```

Lists are created from cons pairs:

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

### function definition

```scheme
(define (square x) (* x x))
;; same as
(define square (lambda (x) (* x x))) ; variable and anonymous function
```