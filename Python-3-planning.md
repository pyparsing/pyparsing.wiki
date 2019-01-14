Which Python 3 version will be targeted? For instance, if f-strings are used, then this will preclude use by Py3 prior to 3.6.

Desired Python 3 features:
- use of nonlocal (3.0)
- except exceptiontype as var: (3.0)
- type annotations
- fstrings
- OrderedDict (3.1)
- autonumbered `str.format` `{}` placeholders (3.1)
- `str.format_map` (3.2)
- `callable()` builtin (3.2)
- `yield from` (3.3)
- `raise Exception from None` to abbreviate exception tracebacks (3.3)
- function `__qualname__` (3.3)


Conversion of examples?
- can be done any time, backward compatibility of examples is not a requirement

Py2 compatibility code to be deleted:
- iterkeys, itervalues, iteritems in ParseResults
- _ustr()
- _MAX_INT
- import compatibility try-excepts
- unicode string literals (`u"lskdjjf"`)
- __nonzero__


