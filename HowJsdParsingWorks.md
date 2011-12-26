How JSD Parsing Works
=====================

JSD parsing is pretty simple. It ignores the structure of your source code, and simply looks at the javadoc-style comments embedded in the code. Javadoc-style comments are c-style comments, but with two asterisks at the beginning of the comment, instead of one; like this:

```
/* a c-style comment (ignored by jsd) */
/** a javadoc-style comment (parsed by jsd) */
```

Within each javadoc-style comment block, jsd looks for javadoc-style tags (words which begin with an "at sign", like `@class` or `@param`) and anchors its parsing around them. It parses tags like this:

```
@myName {myModifier1 myModifier2 myModifier3} myValue My explanatory text.
```

Into an object like this:

```
{
    name: "myName",
    modifiers: [ "myModifier1", "myModifier2", "myModifier3" ],
    value: "myValue",
    text: "My explanatory text."
}
```

Text preceding the first tag in a javadoc-style block is prepended to the text of the first tag. Newlines, and the space-asterisk-space which may follow them, are converted into a single space. So this comment:

```
/**
 * A
 * bee
 * sea.
 * @foo {super duper} rupert Q-bert Krull Protector Reactor.
 * @bar {x y} z
 * @baz
 * zy
 * @bax
 */
```

is parsed into these tags:

```
[{
    name: "foo",
    modifiers: [ "super", "duper" ],
    value: "rupert",
    text: "A bee sea. Q-bert Krull Protector Reactor."
},{
    name: "bar",
    modifiers: [ "x", "y" ],
    value: "z",
    text: ""
},{
    name: "baz",
    modifiers: [ ],
    value: "zy",
    text: ""
},{
    name: "bax",
    modifiers: [ ],
    value: "",
    text: ""
}]
```
