## Diagnostic switches

Pyparsing contains the following `__diag__` switches:

* `__diag__.warn_multiple_tokens_in_named_alternation`
* `__diag__.warn_ungrouped_named_tokens_in_collection`
* `__diag__.warn_name_set_on_empty_Forward`
* `__diag__.warn_on_multiple_string_args_to_oneof`
*` __diag__.enable_debug_on_named_expressions`

All are disabled by default, but you can selectively enable them to get some warnings if your parser uses techniques that may not give you desired results.

To enable a switch, add code similar to the following to your parser code:

    import pyparsing as pp
    pp.__diag__.warn_ungrouped_named_tokens_in_collection = True

#### `__diag__.warn_multiple_tokens_in_named_alternation`
TBD

#### `__diag__.warn_ungrouped_named_tokens_in_collection`
TBD

#### `__diag__.warn_name_set_on_empty_Forward`
TBD

#### `__diag__.warn_on_multiple_string_args_to_oneof`
TBD

#### `__diag__.enable_debug_on_named_expressions`
After enabling this switch, all expressions that are defined with names using `setName()` are automatically enabled for parse-time debugging.

## Write a BNF
TBD

## Use `setName()`, `setDebug()`, and `traceParseAction` to monitor parsing behavior
TBD

## Use `ParseException.explain()` to get more details
TBD

## Use `runTests()` to run multiple test and see where parsers fail to parse
TBD
