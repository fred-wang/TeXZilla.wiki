### Installation

To install TeXZilla, you can download a [release package](https://github.com/fred-wang/TeXZilla/releases) that contains the Javascript files to be used from a Web page, a commonJS program or the command line. You can also do `npm install texzilla` to install the Node Packaged Module.

Note that `TeXZilla-min.js` is relatively big (~410kb) so it is recommended to use HTTP compression so that it is smaller (~70kb) and thus served faster. This is enabled by default on most Web sites, including GitHub gh-pages.

If you want to use the latest development version, you can just link to `http://fred-wang.github.io/TeXZilla/TeXZilla-min.js` or build the program from the GitHub repository. See the [build instructions](https://github.com/fred-wang/TeXZilla#build-instructions).

### Using TeXZilla

* [Usage in a CommonJS program or Web page](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-basic-usage-in-a-commonjs-program-or-web-page)
* [Usage from the command line](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-usage-from-the-command-line)
* [Advanced conversion methods](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-advanced-conversion-methods)
* [Specifying display and RTL modes](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-specifying-display-and-rtl-modes)
* [Handling Parsing Errors](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-handling-parsing-error)
* [Extracting the original TeX source](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-extracting-the-original-tex-source)
* [Setting the DOM Parser and XMLSerializer](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-setting-the-dom-parser-and-xml-serializer)
* [Advanced Parsing Modes](https://github.com/fred-wang/TeXZilla/wiki/Using-TeXZilla#wiki-advanced-parsing-modes)

### Public API

* [toMathMLString](https://github.com/fred-wang/TeXZilla/wiki/Public-API#wiki-texzillatomathmlstring)
* [toMathML](https://github.com/fred-wang/TeXZilla/wiki/Public-API#wiki-texzillatomathml)
* [toImage](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillatoimage)
* [filterString](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillafilterstring)
* [filterElement](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillafilterelement)
* [getTeXSource](https://github.com/fred-wang/TeXZilla/wiki/Public-API#wiki-gettexsource)
* [setDOMParser](https://github.com/fred-wang/TeXZilla/wiki/Public-API#wiki-texzillasetdomparser)
* [setXMLSerializer](https://github.com/fred-wang/TeXZilla/wiki/Public-API#wiki-texzillasetxmlserializer)
* [setSafeMode](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillasetsafemode)
* [setItexIdentifierMode](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillasetitexidentifiermode)

### Advanced Usages

* [Show the TeX source when the user double clicks on a MathML expression](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#wiki-show-the-tex-source-when-the-user-double-clicks-on-a-mathml-expression)
* [Parsing TeX expressions in your Web page](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#wiki-parsing-tex-expressions-in-your-web-page)
* [Using TeXZilla as an &lt;x-tex&gt; tag](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#wiki-web-components-custom-element)
* [Using TeXZilla as a Web server](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#wiki-using-texzilla-as-a-web-server)
* [Using TeXZilla as a stream filter](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#using-texzilla-as-a-stream-filter)
* [Using TeXZilla in your Java programs](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#using-texzilla-in-your-java-programs)
* [Using TeXZilla in your Python programs](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#using-texzilla-in-your-python-programs)
* [Using TeXZilla in your Perl programs](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#using-texzilla-in-your-perl-programs)
* [Using TeXZilla in your Ruby programs](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#using-texzilla-in-your-ruby-programs)
* [Inserting mathematical formulas in a canvas](https://github.com/fred-wang/TeXZilla/wiki/Advanced-Usages#inserting-mathematical-formulas-in-a-canvas)

### Applications and Web pages using TeXZilla

* [TeXZilla Firefox add-on](https://addons.mozilla.org/en-US/firefox/addon/texzilla/)
* [TeXZilla FirefoxOS Web app](https://marketplace.firefox.com/app/texzilla-1/), [source code here](http://r-gaia-cs.github.io/TeXZilla-webapp/)
* [TeXZilla CKeditor plugin](http://ckeditor.com/addon/texzilla), [source code here](https://github.com/r-gaia-cs/CKEditor-TeXZilla/)
* [See complete list](https://github.com/fred-wang/TeXZilla/wiki/Applications--and-Web-pages-using-TeXZilla)

### TeXZilla syntax

TeXZilla uses a [context-free grammar](https://raw.github.com/fred-wang/TeXZilla/master/TeXZilla.jison) based on the one of [itex2MML](http://golem.ph.utexas.edu/~distler/blog/itex2MMLcommands.html), which itself inspired from AMS LaTeX.
The lexical analysis is also based in itex2MML as well as on the
[W3C's unicode.xml file](http://www.w3.org/2003/entities/2007xml/unicode.xml).
See the [TeXZilla commands](https://github.com/fred-wang/TeXZilla/wiki/TeXZilla-Commands) for more details.
