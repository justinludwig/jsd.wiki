How to Tag Your Source Files
============================

JSD ignores the structure of your javascript; it looks only at the javadoc-style comments (c-style comments beginning with a double asterisks: `/** */`) with which you've tagged your javascript. Here's a simple example for a file `foo.js`:

```
/**
 * Declares {@link Foo} class etc.
 * @file foo.js
 * @version 1.2
 */

/**
 * @class Foo
 * The foo class.
 * @constructor Foo
 * @param {int} x The first param.
 * @param {optional string} y The second param.
 */
function Foo(x, y, z) {
    this.x = x; this.y = y; this.z = z;
    this.addToX = aX;
    this.getY = gY;
    return this;
}

/** @property {private int} x An integer property. */
/** @property {private string} y A string property. @see #getY */

/** @function addToX Adds to x. @param {int} x1 Value to add. */
function aX(int x1) {
    this.x += x1;
}

/**
 * @function {string} getY Gets the y value.
 * @return The y value.
 * @since 1.1
 */
function gY() {
    return this.y;
}
```

JSD completely ignores the structure of the javascript in this example. Let's break down the comments:

```
/**
 * Declares {@link Foo} class etc.
 * @file foo.js
 * @version 1.2
 */
```

This comment starts off with some text before the first tag, so the initial text is associated with the first tag (`@file`; `{@link Foo}` is a special-case which renders an html link to the Foo namespace). We could re-write it like this:

```
/**
 * @file foo.js
 * Declares {@link Foo} class etc.
 * @version 1.2
 */
```

Or this:

```
/**
 * @file foo.js Declares {@link Foo} class etc.
 * @version 1.2
 */
```

Either way, we end up with a `@file` tag whose value is `foo.js`, and whose text is `Declare a {@link Foo} class etc.` The `@file` tag has a `@version` subtag with a value of `1.2`.

This next comment contains two top-level tags, `@class` and `@constructor`:

```
/**
 * @class Foo
 * The foo class.
 * @constructor Foo
 * @param {int} x The first param.
 * @param {optional string} y The second param.
 */
```

The `@class` tag declares a class with value of `Foo` and text of `The foo class.` Then the `@constructor` tag declares a constructor with a vlaue of `Foo` (and no text), and with parameters to the constructor of `x` (typed `int` and with text `The first param.`) and `y` (and optional param typed `string` and with text `The second param.`).

Javascript, of course, has no built-in class construct; "class" means whatever the heck you want it to mean. Different frameworks have different mechanisms for declaring "classes", and different mechanisms for declaring the "constructor" functions for them. Instead of trying to interpret a particular syntax as class declaration or a constructor declaration, JSD lets you tag whatever you want as a class or constructor. In this case, we've chosen to insert a tag for the Foo class and constructor above the `function Foo(x, y, z) {...` code.

Javascript also lets your ignore the types and number of parameters you pass to a function. For this "constructor", we've chosen to document two of the three parameters listed in the code, and to tag the second parameter as optional. We've tagged the first parameter as an `int` (which of course isn't even a javascript type) and the second as a `string`. These type values are just arbitrary strings; but if we use a type value of a documented namespace (like `Foo` in this sample), JSD will render it with a link to its definition.

These next two comments are just kind of "floating" in the source, not really tagging any particular lines of code:

```
/** @property {private int} x An integer property. */
/** @property {private string} y A string property. @see #getY */
```

And that's just fine with JSD. These two `@property` tags will be associated with the current namespace, the `Foo` class. We could have saved four precious, precious bytes and combined them into a single comment:

```
/** @property {private int} x An integer property.
  * @property {private string} y A string property. @see #getY */
```

It also might have made more sense to insert these two comments into the `Foo` function, right above the code that creates these properties; JSD is fine with that too:

```
function Foo(x, y, z) {
    /** @property {private int} x An integer property. */
    this.x = x;
    /** @property {private string} y A string property. @see #getY */
    this.y = y;
    this.z = z;
    ...
```

The next comment declares a function `addToX` in the current namespace (`Foo`). Even though the code below it declares a function named `aX`, we've decide to expose it in the Foo api as an `addToX` function (as the `Foo()` function adds it as a method of the constructed object called `addToX`). We've also decided the we're too miserly to afford to waste any newlines on this comment:

```
/** @function addToX Adds to x. @param {int} x1 Value to add. */
```

But for this final comment, we've got newlines to burn:

```
/**
 * @function {string} getY Gets the y value.
 * @return The y value.
 * @since 1.1
 */
```

As with the previous comment, this comment also declares a function (`getY`) for the current namespace `Foo`. And also like the previous comment, the documented function name (`getY`) differs from the name in the code (`gY`); this doesn't bother JSD one bit, since it ignores your code and just looks at the comments.

And in fact, if you omit structural tags like `@function` or `@class`, JSD will generate for you a big fat pile of stinky garbage. If you tagged the last function like this (like you would with "classic" javadoc):

```
/**
 * Gets the y value.
 * @return The y value.
 * @since 1.1
 */
function gY() {
    return this.y;
}
```

JSD would omit the `getY` function completely, and instead add the `@return` and `@since` tags to the previous function (`addToX`), interpreting the text for the `@return` tag as `Gets the y value. The y value.`.
