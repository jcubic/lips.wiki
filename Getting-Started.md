## Installation

You can use LIPS from unpkg

```html
<script src="https://unpkg.com/@jcubic/lips"></script>
```

or download from npm:

```bash
npm install @jcubic/lips
```

You can also use webpack to bundle your dependencies together with LIPS and include that one bundle.

## Running your first script

After you included the LIPS script into your page. You can put your LIPS code into script tag:

```html
<script type="text/x-lips">
   (load "examples/helpers.lips") ;; helpers file have definition of --> macro
   (--> console (log "hello world!"))
<script>
```

You can also use src attribute to run your script:

```html
<script type="text/x-lips" src="script.lips"></script>
```

If you use emacs you can put comment at the beginning

```scheme
;; -*- scheme -*-
```

so you will have Scheme syntax highlighting.