### Show the TeX source when the user double clicks on a MathML expression

This simple [TeXZilla-show-source.js](http://fred-wang.github.io/TeXZilla/examples/TeXZilla-show-source.js) script will show the TeX source when the user double clicks on a MathML equation. See [this example](http://fred-wang.github.io/TeXZilla/examples/getTeXSource.html). Note that you really don't need the TeXZilla parser to do that and can only copy the `getTeXSourceInternal` function (see https://github.com/fred-wang/TeXZilla/blob/master/TeXZilla.jison).

### Parsing TeX expressions in your Web page

This simple [TeXZilla-parse.js](http://fred-wang.github.io/TeXZilla/examples/TeXZilla-parse.js) script will convert the TeX content of all the `<span>` and `<div>` elements with `class="tex"` into inline and display MathML equations. To use it, just do

      <script type="text/javascript" src="TeXZilla-min.js"/>
      <script type="text/javascript" src="TeXZilla-parse.js"/>

      ...

      ... <div class="tex">∑_{n=1}^{+∞} \frac{1}{n^2} = \frac{π^2}{6}</div> ...
      ... <span class="tex">\frac{\sqrt{x_1}}{3} + y^2</span>...

Note that as any normal HTML document, the special characters < and & must be escaped (&amp;lt; and &amp;amp;). See [this example](http://fred-wang.github.io/TeXZilla/examples/convertClientSide.html).

### Web Components Custom Element

You can also use TeXZilla as an [x-tex](https://github.com/fred-wang/x-tex) tag. See [this example](http://fred-wang.github.io/x-tex/demo/).