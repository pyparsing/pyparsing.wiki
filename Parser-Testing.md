Pyparsing 3.0 will introduce some new methods in a `pyparsing_testing` namespace, to add assertions for easy validation of ParseResults and ParseExceptions. The API is still undergoing some revisions, but hopefully these methods will make it easier to write pyparsing parser unit tests using a consistent style and test API.

(These classes were backported to pyparsing 2.4.6 so that you can write automated unit tests of your parsing apps before upgrading to pyparsing 3.0.)

  - `assertParseResultsEquals()`

  - `assertParseAndCheckList()`

  - `assertParseAndCheckDict()`

  - `assertRunTestResults()`

  - `assertRaisesParseException()`

  - `reset_pyparsing_context` context manager, to restore pyparsing
    config settings

    Context manager to be used when writing unit tests that modify pyparsing config values:
    - packrat parsing
    - default whitespace characters.
    - default keyword characters
    - literal string auto-conversion class
    - `__diag__` settings

    Example: 

            with reset_pyparsing_context():
                # temporarily change literal-inlining to use Suppress instead of Literal
                ParserElement.inlineLiteralsUsing(Suppress)
