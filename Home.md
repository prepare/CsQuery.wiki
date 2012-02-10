**CsQuery - C# jQuery Port**

12/1/2011

This project is a complete HTML parser, browser DOM object model implementation, and CSS3 selection engine written in c#. You can manipulate HTML in a way that should be familiar to many web developers, because it's exactly the same way you do it in Javascript.

The DOM implementation is meant to mimic the browser DOM as much as possible, though of course practicalities of strong typing result in some differences. But it should feel very comfortable for anyone familiar with the web document object model and/or jQuery. The objects interact with each other in exactly the same way as the do in a browser.

**Live Like You're Always In A Browser**

CsQuery also includes extensive support for dynamic/expando objects. The *CsQuery.Extend*, *CsQuery.ParseJSON* and *CsQuery.ToJSON* methods let you easily move between JSON markup (or data received from a web request), dynamic objects, and strongly typed objects. jQuery methods which accept objects as key/value pairs generally can accept any kind of C# object in its place - or even a JSON string - and handle it.

CsQuery implements jQuery's *Data* method to let you easily pass data back and forth between the client and server. It renders this as HTMl5 "data-*" attributes, which jQuery natively understands. You can use this for effortless passing of data. It's all JSON behind the scenes. You will probably never see it, though, except when you inspect the HTML output.

**Produce Clean HTML**

CsQuery will always produce nice HTML because it renders from its internal object model. Anything that was inconsistent, ugly, invalid, and so on, probably got parsed away. It will always figure out the right way to quote attributes (and can optionally be told to leave them unquoted if the data permits). It won't let you have duplicate class names. It can throw an error if you try to programatically add an invalid CSS style. (This is generally useful - what it does NOT do is complain if any bad styles are found when parsing HTML, though. Even that's possible - but probably risky. Either way you can disable it if you don't want to be told you're creating invalid CSS). 

Of course if your HTML was horrendous to begin with, it may not parse it into what you had hoped for, but it tries to figure out the intent when there are things like missing tags as much as possible.

**Implementation Status**

At this time nearly all jQuery methods and CSS3 selectors have been implemented. The DOM is completely indexed on tag names, class names, element IDs, and attribute names. 

Because C# is a strongly-typed language, and javascript is not, some decisions needed to me made about overload handling. In most cases it should make sense, but in a few cases new methods have been added to deal with a kind of overload that just isn't possible with C# (e.g. overloaded returns) without skipping types altogether.

Parameters are generally overloaded, rather than untyped, so you still retain the benefits of working with C#.

**Performance**

The index is subselect capable, meaning that complex selectors will still take advantage of the index for successive components. There should be few situations where any selector requires more than a few milliseconds to complete. Only open-text selectors, or something not based on one of the core element types, would require traversing more than a subset of elements initially selected to complete.

The HTML parser should perform very favorably compared to other implementations because it uses a single-pass, non-recursing algorithm. It is designed to be forgiving of mismatched tags. Though I have not done extensive performance testing, basic DOM creation is about 35% slower than HTML Agility Pack in a single test case: parsing the 5 megabyte HTML5 specification. This has over 100,000 HTML elements. *And bear in mind that CsQuery is indexing the entire DOM during this time!* This takes CsQuery about 2.1 seconds to completely load, and HAP about 1.6 seconds.

But once you're done loading it, there is no comparison for selectors. HAP is not indexed - a simple selector can take as much time to complete as it did to load the whole DOM. You could perform a dozen complex CSS selectors with CsQuery in a few milliseconds. In my example above, selection of "div span" resulting in over a thousand elements takes about 10 ms on my PC with CsQuery. Selecting just "div" with HAP takes several seconds. I am not sure how you'd do the equivalent child selector "div span" with HAP. I set up a loop to perform a "span" select within each of the 2300 or so elements initially selected, and gave up before it finished.

Note: I am not criticizing HAP by any means. Rather, as a well-regarded and widely-used HTML parsing tool, it's a good benchmark for this project. 

The DOM load time should not be a practical performance problem for real-world use. It's probably faster than, say, something like WebForms doing its thing, anyway. But if this were to be used in a high-load situation, there are some other things that could be done to further optimize without too much effort, such as caching the DOM in memory for page loads and cloning it, instead of reloading/parsing each time. (Cloning takes about half as much time as loading and parsing).

**Stability**

There is fairly good test coverage right now including most of the jQuery tests ported from Javascript. I am using the project in several production web sites. I consider the code to be stable at this point. I will continue to add tests over time or as bugs are found.

**Documentation**

Well that's a bit lacking right now, but I will begin work as soon as this is officially called 1.0.
