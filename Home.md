**CsQuery - C# jQuery Port**

This project is a complete HTML parser and selection engine written in c# with a limited jQuery API implementation. It parses HTML into a DOM model and operates against that model using the same methods as jQuery.

The implementation is very limited right now (see readme) but includes the most commonly used selectors and DOM manipulation methods. Method implementation is generally easy around the model (each method is only a few lines) and I encourage anyone who is interested to help flesh this out. I created it to serve a specific need and implemented only the methods and selectors I needed, so while I intend to continue work on it, it may not be rapid.

The HTML parser should perform very favorably compared to other implementations because it uses a single-pass, non-recursing algorithm. It is designed to be forgiving of mismatched tags.

There is a test suite which needs cleaning up but I will add to the repository soon.