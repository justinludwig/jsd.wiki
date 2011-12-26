How to Add a Tag
================

Let's say we want to add an `@xhr` tag to functions that make xhr requests, so we can look at the api docs to see which functions make xhr requests, and what xhr requests are made overall by the api.

### Tag your code

The first step is to tag your javascript code with this new tag. Let's tag our code like this:

```
/**
 * @function listWidget Lists all widgets.
 * @xhr Gets list of all widgets.
 */
function listWidgets() {
    ...
}

/**
 * @function showWidget Shows a widget.
 * @param {string} id Id of widget to show.
 */
function showWidget(id) {
    ...
    /** @xhr Gets widget details. */
    var result = xhr("GET", "/widgets/" + id);
    ...
}

/**
 * @function buyWidget Buys a widget.
 * @param {string} id Id of widget to buy.
 * @xhr Gets user's current transaction id.
 * @xhr Posts widget to user's current transaction.
 */
function buyWidget(id) {
    ...
}
```

Note that for the first function, we added the `@xhr` tag in the same comment block as the `@function` tag, whereas in the second we added the tag in a different comment block, one right above the call to our custom xhr function -- but still located under the correct `@function` tag. For the third function, we make two xhr requests, so we've tagged it twice.

### The simplest way to list tags

JSD always parses every tag, even tags it has no knowledge about, and adds them to its master `tags` array. So even without any code or configuration changes, we can just modify one of the templates with which we run jsd, and have it print out the `@xhr` tag instances. In this case, let's just modify the default index template (`template/defalut/index.jst`) to add the following at the top of the file, right after the project detail:

```
<%@ page file="index.html" %>
<%
header("Index");
detail(jsd.project);
// start of added code
%>

<h2>XHR Requests</h2>
<ul>
<%
for (var i = 0, tag; tag = jsd.tags[i]; i++) {
    if (tag.name == "xhr") {
%>
    <li><%= tag.value =%> <%= tag.text %></li>
<%
    }
}
%>
</ul>

// end of added code
%>
...
```

If you ever used a templating system like asp, jsp, php, etc, you'll recognize that in jst templates, the stuff between `<%` and `%>` tags is multi-line code; the stuff between `<%=` and `%>` tags is a single line of code that's evaluated and printed; the stuff between `<%@` `%>` is inscrutable language-specific directives; and everything outside of the `%` tags is literal content that's just printed directly.

So with the above change, we loop through the master tags list, and for each tag whose name is `xhr`, we print the tag's text as a bullet in a bulleted list. When jsd parses tags, it interprets any bracketed text immediately following the tag name as the tag's modifiers; the first unbracketed word following the tag name as the tag's values; and the rest of the text as the tag's text. So the following tag:

```
@myName {myModifier1 myModifier2 myModifier3} myValue My explanatory text.
```

is parsed into this object by jsd:

```
{
    name: "myName",
    modifiers: [ "myModifier1", "myModifier2", "myModifier3" ],
    value: "myValue",
    text: "My explanatory text."
}
```

And so the simple `@xhr` tags we've used so far, like this:

```
@xhr Gets list of all widgets.
```

will be parsed into this:

```
{
    name: "xhr",
    value: "Gets",
    text: "list of all widgets."
}
```

For tags where there isn't really a value, like the way we're using `@xhr`, we can simply join the value and the text property of the parsed tag object when we display the tag:

```
<%= tag.value =%> <%= tag.text %>
```

### Using more sophisticated tags

Let's take advantage of the extra `value` and `modifiers` properties that jsd will parse out, and add `{GET}` and `{POST}` modifiers to the `@xhr` tag, and specify as its value the requested url. This is how we'd re-tag our code:

```
/**
 * @function listWidget Lists all widgets.
 * @xhr {GET} /widgets Gets list of all widgets.
 */
function listWidgets() {
    ...
}

/**
 * @function showWidget Shows a widget.
 * @param {string} id Id of widget to show.
 */
function showWidget(id) {
    ...
    /** @xhr {GET} /widgets/[id] Gets widget details. */
    var result = xhr("GET", "/widgets/" + id);
    ...
}

/**
 * @function buyWidget Buys a widget.
 * @param {string} id Id of widget to buy.
 * @xhr {GET} /transactions/current Gets user's current transaction id.
 * @xhr {POST} /transactions/[id] Posts widget to user's current transaction.
 */
function buyWidget(id) {
    ...
}
```

The `@xhr` tag for the `listWidgets` function now will parsed like this:

```
{
    name: "xhr",
    modifiers: [ "GET" ],
    value: "/widgets",
    text: "Gets list of all widgets."
}
```

And we can print out the `@xhr` tags like this:

```
<%@ page file="index.html" %>
<%
header("Index");
detail(jsd.project);
// start of added code
%>

<h2>XHR Requests</h2>
<ul>
<%
for (var i = 0, tag; tag = jsd.tags[i]; i++) {
    if (tag.name == "xhr") {
%>
    <li><%= tag.modifiers.join(" ") %> <em><%= tag.value =%></em> <%= tag.text %></li>
<%
    }
}
%>
</ul>

// end of added code
%>
...
```

### Using top-level tags

We can get the jsd TopLevelModeler to create an array of our `@xhr` tags and add it to the `jsd` object. All we have to do is add `"xhr"` to the array of `topLevelTags` in our config file (`conf/default.conf.js`):

```
JSD.topLevelModeler.topLevelTags = [
    "class",
    "end",
    ...
    // start of added code
    "xhr"
    // end of added code
];
```

Now we can print out the `@xhr` tags like this:

```
<%@ page file="index.html" %>
<%
header("Index");
detail(jsd.project);
// start of added code
%>

<h2>XHR Requests</h2>
<ul>
<%
for (var i = 0, tag; tag = jsd.xhrs[i]; i++) {
%>
    <li><%= tag.modifiers.join(" ") %> <em><%= tag.value =%></em> <%= tag.text %></li>
<%
}
%>
</ul>

// end of added code
%>
...
```

### Using parent-child relationships

We can get the jsd HierarchicalModeler to create an array of each `@xhr` tag under a `@function` tag, and add it as a child property of the `@function` tag. All we have to do is add `"xhr"` to the `childToParents` map in our config file (`conf/default.conf.js`). This structure maps the name of a child tag (`xhr`) to an array of the names of possible parent tags. Each child tag with that name will be added to the nearest tag which preceded it that's named with one of the configured parent names. In our case, let's say an `@xhr` tag can be the child of either a `@constructor`, `@event`, or `@function` tag:

```
JSD.hierarchicalModeler.childToParents = {
    "...": ["param"],
    author: JSD.topLevelModeler.topLevelTags,
    constructor: ["class"],
    ...
    xhr: ["constructor", "event", "function"]
};
```

Now in our index template, we can print out the functions (or constructor or event tags) which have `@xhr` tags like, using the `linkTo()` function to render links to the function's documentation:

```
<%@ page file="index.html" %>
<%
header("Index");
detail(jsd.project);
// start of added code
%>

<h2>Functions Which Make XHR Requests</h2>
<ul>
<%
for (var i = 0, tag; tag = jsd.tags[i]; i++) {
    if (tag.xhrs) {
%>
    <li><%= tag.name %> <%= jsd.linkTo(tag.value) %></li>
<%
    }
}
%>
</ul>

// end of added code
%>
...
```

We can print out the each `@xhr` tag's details in its parent function. With the default template, this means editing the `detail()` function in the `template/default/_utl.jst` file. When we were just tagging functions with a simple `@xhr` tag with no modifiers, we could just use the `_utl.jst` template's `simpleAnnotationList()` function to print that tag like a simple annotation tag (like `@extends` or `@throws`; and if we knew we'd have only one `@xhr` tag per function, like the `@return` or `@deprecated` tags, we could use the `simpleAnnotation()` function):

```
function detail(tag) {
    var localName = tag.value.replace(/.*\./, "");
%>

<div class="detail <%= tag.name %>">
...
<%
    ...
    simpleAnnotation(tag, "version");
    simpleAnnotation(tag, "timestamp");
    // start of added code
    simpleAnnotationList(tag, "xhr");
    // end of added code
%>
</div>

<%
}
```

But since we're now using the `@xhr` tag in a more sophisticated way, with a value and modifiers, we might want to print it manually, in a definition list:

```
function detail(tag) {
    var localName = tag.value.replace(/.*\./, "");
%>

<div class="detail <%= tag.name %>">
...
<%
    ...
    simpleAnnotation(tag, "version");
    simpleAnnotation(tag, "timestamp");
    // start of added code
    if (tag.xhrs) {
%>
<h5>XHR Requests</h5>
<dl>
<%
        for (var i = 0, xhr; xhr = tag.xhrs[i]; i++) {
%>
    <dt><%= xhr.modifiers.join(" ") %> <em><%= xhr.value %></em></dt>
    <dd><%= xhr.text %></dd>
<%
        }
%>
</dl>
<%
    }
    // end of added code
%>
</div>

<%
}
```

But because we're super lazy, and this list of `@xhr` tags looks pretty much exactly the same as a list of `@param` tags, we're just going to use the `paramsDetail()` function already defined in the `_utl.jst` template:

```
function detail(tag) {
    var localName = tag.value.replace(/.*\./, "");
%>

<div class="detail <%= tag.name %>">
...
<%
    ...
    simpleAnnotation(tag, "version");
    simpleAnnotation(tag, "timestamp");
    // start of added code
    if (tag.xhrs) {
%>
<h5>XHR Requests</h5>
<%
        paramsDetail(tag, tag.xhrs);
    }
    // end of added code
%>
</div>

<%
}
```

This will print out pretty much the same html as the manual example above.
