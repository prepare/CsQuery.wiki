**CsQuery - C# jQuery Port**

12/1/2011

This project is a complete HTML parser, browser DOM object model implementation, and CSS3 selection engine written in c#. You can manipulate am HTML representation in a way that should be familiar to many web developers, because it's exactly the same way you do it in Javascript.

The DOM implementation is meant to mimic the browser DOM as much as possible, though of course practicalities of strong typing result in some differences. But it should feel very comfortable for anyone familiar with the web document object model and/or jQuery. The objects interact with each other in exactly the same way as the do in a browser.

**Live Like You're Always In A Browser**

CsQuery also includes extensive support for dynamic/expando objects. The *CsQuery.Extend*, *CsQuery.ParseJSON* and *CsQuery.ToJSON* methods let you easily move between JSON markup (or data received from a web request), dynamic objects, and strongly typed objects. jQuery methods which accept objects as key/value pairs generally can accept any kind of C# object in its place - or even a JSON string - and handle it.

**Implementation Status**

At this time nearly all jQuery methods are complete. There are still a few holes with CSS selector coverage but about 90% of all CSS3 selectors are supported. The last couple will be updated (time permitting) in a day or two. CsQuery parses HTML into a DOM model and operates against that model using the same methods as jQuery.

The DOM is completely indexed on tag names, class names, element IDs, and attribute names. The index is subselect capable, meaning that complex selectors will still take advantage of the index for successive components. There should be few situations where any selector requires more than a few milliseconds to complete. Only open-text selectors, or something not based on one of the core element types, would require traversing more than a subset of elements initially selected to complete.

**Performance**

The HTML parser should perform very favorably compared to other implementations because it uses a single-pass, non-recursing algorithm. It is designed to be forgiving of mismatched tags. Though I have not done extensive performance testing, basic DOM creation is about 35% slower than HTML Agility Pack. *Bear in mind that CsQuery is indexing the entire DOM during this time!* 

But once you're done loading it, there is no comparison for selectors. HAP is not indexed - a simple selector can take as much time to complete as it did to load the whole DOM. You could perform a dozen complex CSS selectors with CsQuery in a fraction of a second.

Note: I am not criticizing HAP by any means - rather, as a well-regarded and widely-used HTML parsing tool, it's a good benchmark for this project.

The DOM load time should not be a practical performance problem for real-world use. It's probably faster than, say, something like WebForms doing its thing, anyway. But if this were to be used in a high-load situation, there are a great many things that could be done to optimize without too much effort, such as caching the DOM in memory for page loads and cloning it, instead of reloading/parsing each time. (Cloning takes about 1/2 the time as loading and parsing).

**Stability**

There is fairly good test coverage right now including most of the jQuery tests ported from Javascript. I am using the project in several production web sites. I consider the code to be stable at this point. I will continue to add tests over time or as bugs are found.

**Documentation**

Well that's a bit lacking right now, but I will begin work as soon as this is officially called 1.0.
