Some notes about things that work different in (La)TeX and TeXZilla.

## Symbols

TeXZilla support most of (La)TeX symbols. If you find one symbol that TeXZilla not support please create a issue.

## Commands

TeXZilla support most of (La)TeX mathematical commands, e.g. `\frac{}{}`, `\int`, ... If you find one command that TeXZilla not support please create a issue.

Please note that in (La)TeX symbols are input as commands but TeXZilla don't see they in the same way.

## Non-(La)TeX Commands

TeXZilla support some non-(La)TeX commands that came from MathML like:

- `\mn`
- `\ms`
- `\mtext`

## Environments

**TeXZilla only support environments that can be used inside mathematical mode.**

The follow (La)TeX environments are available:

- array

The follow environments from amsmath package are available:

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