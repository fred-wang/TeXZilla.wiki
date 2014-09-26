## TeXZilla Commands

### General description

TeXZilla is a Javascript LaTeX-to-MathML converter compatible with Unicode.
MathML is the standard markup to render mathematical formulas on Web pages
(and related media such as ebooks, mobile apps, mail clients etc), Javascript is
the programming language natively supported by Web rendering engines and Unicode
the standard for character encoding. This essentially means that these languages
provide a way to *display* mathematical formulas in all modern Web-based
systems.

LaTeX is a typesetting system that is particularly popular for producing
technical and scientific documentation. In particular, it defines a syntax
to easily *write* mathematical formulas on the keyboard.
However, note that the LaTeX language is not really standard.
The reference LaTeX support used by TeXZilla is the one provided by
[itex2MML](https://golem.ph.utexas.edu/~distler/blog/itex2MMLcommands.html),
which is itself based on AMS LaTeX and should cover what most people need
to write mathematical formulas. TeXZilla is intended to remain small and will
not support all the imaginable LaTeX commands (even less those used in non-math
mode). For a LaTeX-to-XML converter with a very good coverage see
[LaTeXML](http://dlmf.nist.gov/LaTeXML/) instead.

### Basic syntax and Unicode characters

If you are not familiar with LaTeX, the idea is to use special commands like
`\frac{a^2+b}{13}` to write a fraction or
`\begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}` to write
matrices. Note that the reserved characters can be obtained by special commands
for example `\backslash \{ \}` for backslashes and braces. A very good
overview is provided on
[WikiBooks](https://en.wikibooks.org/wiki/LaTeX/Mathematics).

LaTeX tries to interpret the mathematical tokens with basic semantics and this
has impact on the mathematical rendering. For example the `+` is an operator
and will have special spacing, the two digits `13` form a single number and
the letter `a` is a mathematical variable displayed in italic. TeXZilla tries
to generalize that to any unicode characters, for example you can
write `∑_{n=1}^{+∞} \frac{1}{n^2} = \frac{π^2}{6}` or
`س = \frac{-ب\pm\sqrt{ب^٢-٤اج}}{٢ا}` and the summation symbol `∑` will be
interpreted as an operator while the Arabic letter `س` is interpreted as a
mathematical variable.

### Main differences with itex2MML

You are invited to take a look at the [itex2MML commands](https://golem.ph.utexas.edu/~distler/blog/itex2MMLcommands.html) to get a good summary of what is
supported. The main differences are the following:

* By default, TeXZilla follows the LaTeX convention that `xy` is interpreted
  as two variable names while itex2MML instead focuses on making `sin` one
  single function name. However, you can use
  [setItexIdentifierMode](https://github.com/fred-wang/TeXZilla/wiki/Public-API#texzillasetitexidentifiermode) to modify
  TeXZilla's behavior and align on itex2MML's one. See also what is indicated
  on the itex2MML page.

* TeXZilla was first designed to be used in Javascript programs while itex2MML
  was designed to be used as a stream filter for HTML markup. As a consequence
  some special characters used in HTML markup might be interpreted differently.
  For example, the itex2MML page indicates that `a < b` is not supported, while
  it is accepted by TeXZilla. Similarly, the
  `\begin{svg} ... \end{svg}` environment (and its associated
  `\includegraphics` command) that allows to embed SVG markup is not supported
  by TeXZilla

* The space commands `\rlap`, `\llap`, `\ulap` and `\dlap` are not supported
  by TeXZilla. Note that they are not mentioned on the itex2MML page, where
  the `\mathrlap`, `\mathllap` and `\mathclap` commands are preferred.

* The `<maction>` commands `\fghilight`, `\fghighlight`, `\bghilight`, and
  `\bghighlight` are not supported by TeXZilla. Note that they generate
  `actiontype` attributes that are not mentioned in the MathML3 specification
  and a fortiori not supported by MathML rendering engines.

* TeXZilla supports arbitrary Unicode characters and tries to interpret their
  semantics using the information from the
  [W3C's unicode.xml file](http://www.w3.org/2003/entities/2007xml/unicode.xml)
  and other custom rules (or otherwise fallback to `<mtext>`). You can always
  override this semantics using the commands `\mi` (mathematical identifier),
  `\mn` (number), ̀\mo` (operator), `\ms` (string) and `\mtext` (text).
  These are not supported by itex2MML, which operates on ASCII input instead.
