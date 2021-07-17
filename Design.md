The present document describes the current concept that will be implemented in the library.

## Purpose

There are a couple of requirements that drive the development of `hyperscript`:
- zero-cost abstraction on top of the DOM
- simple and resemble writing plain HTML or Elm code
- unopinionated
- cheap to update a component
- support events and scoped CSS
- work on the server as a simple static page generator

From that, both Svelte and Imba are inspirations.

**EDIT**:

I recently created a library called [`xom`](https://github.com/schneiderfelipe/xom/) which is a low-level, multi-purpose XML-to-DOM compile-time converter.
`xom` supports a simple but flexible callback system, so that all we have to worry about is understanding the input structure.
For instance, [I made a JSX-like system *and* a simple example application in under 100 lines of useful code](https://github.com/schneiderfelipe/xom/blob/0fa0d14b09793c7a974a0cd582c4c50764048d72/examples/buttons/index.nim#L24).

Sketch (new):

createElement refactoring
- parse the first argument as a CSS selector
- loop through the remaining arguments and apply a single function
  - this function calls another function to detect the argument as
    - attribute
    - event
    - node (element or text)
    - collection of properties (i.e., attribute or event)
    - collection of nodes
  - based on the detection, different argument lists are populated in place
  - for the case of collections, the same function is called recursively
    - this allows perfect flattening of collections of collections of...
  - in the end, all we do is delegate arguments to
    - attr(...)
    - append(...)
    - on(...)

---

**Old design proposal starts here**:

## Types

Not dealing with DOM elements directly helps abstract things, especially for making things work with other backends as well. A single type wrapping a DOM element node is thus warranted:

```nim
type Component =
  node: Element
  ...
```

(An alternative would be using a distinct type, if nothing more than the element is actually necessary.)

## Low-level API

(Function level.)

Then we can wrap the DOM, first with (inlinable) functions, but they can become templates in the future if required:

```nim
# https://github.com/sveltejs/svelte/blob/9467e4a7802160729a4cb63cb1c693e16b3da303/src/runtime/internal/dom.ts#L140
func detach(node: Node) =
  node.parentNode.removeChild(node)

...
```

## High-level API

(Object level.)

When this lower-level API is up and running with minimum requirements, we'll need an actual `hyperscript` implementation. This is a macro that writes code for a component. Both Svelte and Imba produce functions, so I think we should too. Imba produces a memoized render function, while Svelte produces creation, mount, detach, update functions, and maybe more. The nice thing with Imba is that calling render many times has almost zero-cost and only updates the component, but this function is, in general, more complicated than Svelte. As such, I think a hybrid approach is warranted, and a Nim approach would use common constructors and destructors:

```nim
var count = 0

let
  d1, d2 = create("div")
  b1, b2 = create("button")
  t1 = text("+")
  t2 = text("-")

func e1 (e: Event) =
  count += 1

func c: Component =
  # Create the component
  self = d1
  self.append(b1, d2, b2)
  b1.append(t1)
  b2.append(t2)
  b1.listen("click") do (e: Event) -> void:
    e1(e)
    self.update
  # ...

func u(self) =
  # The component is created, and we only need to update it
  # Here's all the dynamic content and resembles the non-cached part of Imba's render
  d2.text(count)

func d (self) =
  # Remove stuff, detach listeners
  # Also called from destructor

# Almost a CRUD interface ;)
let c = initComponent(c, u, d)
c.create  # and mount, which compares a point in the DOM and attaches only what is required
```

## Hyperscript API

(Macro level.)

This is the `h` macro, which lazyily checks its arguments and creates the code above. Things are inserted in update if they access identifiers. One thing to note is that it doesn't nest: `h` calls in arguments are reinterpreted, but other than that they behave the same (it's an implementation detail):

```nim
h(".container",
  h("button", "+", onclick=(e: Event) => count += 1),
  h("div", count),
  h("button", "-", onclick=(e: Event) => count -= 1),
)
```

Things to note:
- the macro should not have colossal logic code: delegate to runtime functions that can be made into templates if needed (after all, I want to show DOM calls in the final code)
- the primary responsibility of the macro is checking its arguments and delegating work to other functions/templates, at most determining if the arguments depend on identifiers or not (are literal, are trivial, etc.), so that functions are called in the right place (at creation, at updating, etc.)

### Step-by-step

The macro `h` (a.k.a. `createElement`) calls internally a `hImpl` that keeps track of (at least) three statement lists (`cs`, `us`, and `ds`) for creating, updating, and detaching functions. It only works with `untyped` values and requires at least a single argument (a CSS selector), and for each argument, it checks stuff and delegates to compile-time functions that update in place the three statement lists:
- the first argument (CSS selector) is delegated to a `hSelector` function
- `key=value` and `key: value` ASTs are delegated to a `hPair` function
- `{...}` ASTs are delegated to a `hPairs` function
  - it goes over each element and either delegate to `hPair` or recursively to `hPairs` again, but not more
  - in unknown situations, it delegates work to a template to calculate updates at runtime
- `[...]` and `(...)` ASTs are delegated to a `hChildren` function
  - it goes over each element and either delegate to `hChild` or recursively to `hChildren` again, but not more
  - in unknown situations, it delegates work to a template to calculate updates at runtime
- `"..."` and `h(...)` are delegated to a `hChild` function
  - the function either treats text, or calls `hImpl` and updates the statement lists with the resulting statement lists
- anything else is delegated to `hGeneral`
  - anything else calls a template to calculate updates at runtime, which calls the fallback templates of `hPairs` or `hChildren` accordingly
    - the choice is made using types: tables and sequences/arrays of tuples are pairs, sequences/arrays or anything else are children, a single string is a child too

The final code structure is flat, in the sense that components are not nested. For that, `h` calls within `h` calls are treated specially, which is possible due to an intermediate `hImpl` returning the three statement lists. The parent component then looks at those statement lists and
- add creation to creation, update to update, and detachment to detachment
- append the root of the child structure to itself, which is done by looking for the first statement in the creation list

Nested calls to `h` work because `hImpl` is recursive, and variables won't clash if they get generated in a given order (using some global `getNextIdent()` function).