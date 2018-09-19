This page will serve as a notice for planned release of features and bug-fixes in upcoming releases. I may not list every little change planned, just the main release drivers. Dates are omitted on purpose.

Pyparsing 3.0.0
- drop support for Python 2.x

Pyparsing 2.3.0
- fix inconsistencies in ParseResults structure-building which may break some current code

Pyparsing 2.2.2
- add LICENSE, CONTRIBUTING, and CODE_OF_CONDUCT files to repo, and include in source tarball
- fix issue with ParseResults returned from a parse action in another level of ParseResults (may have to move to 2.3.0)
- fix ParseResult returned from SkipTo to be consistent (may have to move to 2.3.0)
- convert IndexError's raised in parse actions to ParseExceptions that wrap the original IndexError (may have to move to 2.3.0)
- add PrecededBy for lookbehind expression (complement to FollowedBy)

Pyparsing 2.2.1 (released in September, 2018)
- main emphasis is migrating source control over to GitHub, with proper mods to setup.py for right 'pip install' behavior, now that many pivotal modules depend on pyparsing
- fix DeprecationWarning in Python 3.7


