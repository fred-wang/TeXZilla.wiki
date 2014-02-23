Some notes about things that work differently in (La)TeX and TeXZilla.

## Symbols

TeXZilla supports most of (La)TeX symbols. If you find one symbol that TeXZilla does not support please open an issue.

## Commands

TeXZilla supports most of (La)TeX mathematical commands, e.g. `\frac{}{}`, `\int`, ... If you find one command that TeXZilla does not support please open an issue.

Please note that in (La)TeX symbols are input as commands but TeXZilla don't see they in the same way.

The following commands from `hyperref` package are available:

- `\href`

The following commands from `tensor` package are available:

- `\tensor`

## WebTeX Commands

More information about WebTeX can be found [here](http://golem.ph.utexas.edu/~distler/WebTeX/docs/wtxsec1.html).

- `\space`
- `\tensor`
- `\multiscripts`
- `\root`
- \bghilight{colourspec}{expression}

## Non-(La)TeX Commands

TeXZilla supports some non-(La)TeX commands that came from MathML like:

- `\itexnum`
- `\mi`
- `\mn`
- `\mo`
- `\ms`
- `\mtext`

## Environments

**TeXZilla only supports environments that can be used inside mathematical mode.**

The following (La)TeX environments are available:

- array

The following environments from amsmath package are available:

- aligned
- cases
- gathered
- matrix
- pmatrix
- bmatrix
- Bmatrix
- vmatrix
- Vmatrix
- smallmatrix
- split