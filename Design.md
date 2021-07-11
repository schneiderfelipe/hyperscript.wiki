The present document describes the current concept that will be implemented in the library.

## Purpose

There are a couple requirements that drive the development of `hyperscript`:
- it must be a zero-cost abstraction on top of the DOM
- it must be simple and resemble writing plain HTML or Elm code
- it must be unopinionated
- it must be cheap to update a component
- it must support events and scoped CSS
- it must work on the server as a simple static page generator

From that, both Svelte and Imba are inspirations.

## Types

Not dealing with DOM elements directly is useful for abstracting things, especially for making things work with other backends as well. A single type wrapping a DOM element node is thus warranted:

```nim
type Component =
  node: Element
  ...
```

(An alternative would be using a distinct type, if nothing more than the element is actually necessary.)

## Low-level API

Then we can wrap the DOM, first with (inlinable) functions, but they can become templates in the future if required:

```nim
# https://github.com/sveltejs/svelte/blob/9467e4a7802160729a4cb63cb1c693e16b3da303/src/runtime/internal/dom.ts#L140
func detach(node: Node) =
  node.parentNode.removeChild(node)

...
```

## High-level API

When this lower level API is up and running with minimum requirements, we'll need an actual `hyperscript` implementation. This is a macro that writes code for a component. Both Svelte and Imba produce functions, so I think we should too. Imba produces a memoized render function, while Svelte produces creation, mount, detach, update functions and maybe more. The nice thing with Imba is that calling render many times has almost zero-cost and only updates the component, but this function is in general more complicated than Svelte. As such I think a hybrid approach is warranted, and a Nim approach would use common constructors and destructors:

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
  # The component is created and we only need to update it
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

This is the `h` macro, which lazyily checks its arguments and creates the code above. Things are inserted in update if they access identifiers. One thing to note is that it doesn't nest: `h` calls in arguments are reinterpreted, but other than that they behave the same (it's an implementation detail):

```nim
h(".container",
  h("button", "+", onclick=(e: Event) => count += 1),
  h("div", count),
  h("button", "-", onclick=(e: Event) => count -= 1),
)
```

Things to note:
- the macro should not have huge logic code: delegate to runtime functions that can be made into templates if needed (after all I want to show DOM calls in the final code)
- the main responsibility of the macro is checking its arguments and delegating work to other functions/templates, at most determining if the arguments depend on identifiers or not (are literal, are trivial, etc.), so that functions are called in the right place (at creation, at update, etc.)