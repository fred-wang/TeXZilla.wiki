### Usage in a CommonJS program or Web page

You can use TeXZilla in a commonJS program:

      var TeXZilla = require("./TeXZilla");
      console.log(TeXZilla.toMathMLString("\\sqrt{\\frac{x}{2}+y}"));

or from a Web page:

      <script type="text/javascript" src="TeXZilla-min.js"></script>
      ...
      var MathMLElement = TeXZilla.toMathML("\\sqrt{\\frac{x}{2}+y}");

### Public API

      TeXZilla.toMathMLString = function(aTeX, aDisplay, aRTL, aThrowExceptionOnError)

  converts the TeX string aTeX into a MathML source. The optional boolean
  aDisplay and aRTL indicates whether the MathML output should be in display
  mode and in RTL direction respectively. An optional boolean aThrowExceptionOnError
  was introduced in TeXZilla 0.9.3 and indicates whether TeXZilla should throw an
  exception when parsing fails (instead of the default behavior of returning the
  error message in an `<merror>` element).

      TeXZilla.toMathML = function(aTeX, aDisplay, aRTL, aThrowExceptionOnError)

  is the same as TeXZilla.toMathMLString, but returns a MathML DOM element. This
  requires to have a DOMParser API available (see TeXZilla.setDOMParser below).

      TeXZilla.getTeXSource = function(aMathMLElement)

  returns the TeX source attached to aMathMLElement via a semantics annotation
  or null if none is found. aMathMLElement is either a string or a MathML DOM
  element. This requires to have a DOMParser API available (see
  TeXZilla.setDOMParser below).

      TeXZilla.setDOMParser = function(aDOMParser)

  sets TeXZilla's DOMParser to the DOMParser instance aDOMParser. Note that
  TeXZilla tries to automatically initialized its DOMParser to `new DOMParser()`
  and otherwise leave it null.

### Setting the DOM Parser

  If `new DOMParser()` does not work in your Javascript program, you must set the DOM parser by hand.
  For example using Mozilla's XPCOM interface:

      TeXZilla.setDOMParser(Components.
                            classes["@mozilla.org/xmlextras/domparser;1"].
                            createInstance(Components.interfaces.nsIDOMParser));

  or for Firefox Add-on SDK:

      var {Cc, Ci} = require("chrome");
      TeXZilla.setDOMParser(Cc["@mozilla.org/xmlextras/domparser;1"].
                            createInstance(Ci.nsIDOMParser));
### Handling Parsing Error

By default, TeXZilla will return parsing errors in an `<merror>` element. You can change that behavior by specifying aThrowExceptionOnError = true when calling `TeXZilla.toMathMLString` or `TeXZilla.toMathML`. In that case, TeXZilla will throw an exception that you can catch normally. See [this example](http://fred-wang.github.io/TeXZilla/examples/handleParsingError.html) that demonstrates an automatic preview.

### Extracting the original TeX source

The TeXZilla converter will save the TeX source in a [semantics annotation](https://developer.mozilla.org/en-US/docs/Web/MathML/Element/semantics). You can retrieve it using `TeXZilla.getTeXSource`. See [this example](http://fred-wang.github.io/TeXZilla/examples/getTeXSource.html) to show the TeX source when the user double clicks on a MathML equation. Note that other tools may access this TeX source such as the [MathML copy](https://addons.mozilla.org/en-US/firefox/addon/mathml-copy/) add-on.

### Parsing TeX expressions in your Web page

This simple script will convert the TeX content of all the `<span>` and `<div>` elements with `class="tex"` into inline and display MathML equations:

      TeXZilla-parse.js

      (function() {
        window.addEventListener("DOMContentLoaded",  function() {
          var i;
          var spans = document.querySelectorAll("span.tex");
          for (i = 0; i < spans.length; i++) {
            spans[i].parentNode.
              replaceChild(TeXZilla.toMathML(spans[i].textContent), spans[i]);
          }
          var divs = document.querySelectorAll("div.tex");
          for (i = 0; i < divs.length; i++) {
            divs[i].parentNode.
              replaceChild(TeXZilla.toMathML(divs[i].textContent, true), divs[i]);
          }
        });
      })();

To use it, just do

      <script type="text/javascript" src="TeXZilla-min.js"/>
      <script type="text/javascript" src="TeXZilla-parse.js"/>

      ...

      ... <div class="tex">∑_{n=1}^{+∞} \frac{1}{n^2} = \frac{π^2}{6}</div> ...
      ... <span class="tex">\frac{\sqrt{x_1}}{3} + y^2</span>...

Note that as any normal HTML document, the special characters < and & must be escaped (&amp;lt; and &amp;amp;). See [this example](http://fred-wang.github.io/TeXZilla/examples/convertClientSide.html).

### Web Components Custom Element

TODO: try http://www.x-tags.org/???