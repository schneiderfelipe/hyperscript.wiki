It turns out that we can use the `xmltree` library at compile-time. This is like a *lingua franca* for building webpages: one can generate those objects at compile-time by many different methods. A nice and simple design would be to make `hyperscript` one of those methods.

For that one would require a way of transforming that compile-time representation into DOM calls. This is outside the scope of this library, which is good, because it is a problem well suited for a separate library.

In order for it to be flexible, we need:
- a function `XmlNode -> NimNode` to be used at compile-time
- this function can accept optional callbacks for triggering things like when an attribute is about to be inserted, etc.