(in progress)

## Why do I only get the last value for a results name, when there are multiple matches?

The trailing '*' is there in `setResultsName` for those cases where you use the short form of `setResultsName`: `expr("name*")` vs `expr.setResultsName("name", listAllMatches=True)`. If you prefer calling `setResultsName`, then I would not use the '*' notation, but would pass the `listAllMatches` argument.

## What is the difference between Or and MatchFirst?

## How do I evaluate the results from parsing `infixNotation`?

This will take a very long answer. For now, refer to SimpleBool.py in the examples for how to parse and evaluate infix of Boolean NOT, AND, and OR expressions; and eval_arith.py for 5-function arithmetic.

