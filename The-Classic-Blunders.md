Here are some of the more common parser development mistakes that creep into even advanced pyparsing parsers (under construction - more details to come):

* `Word("start")` should be `Literal("start")`
* `Word(printables + " ")` will match *everything*
* `OneOrMore(Word(alphas)) + "end"` should be `OneOrMore(Word(alphas), stopOn="end") + "end"`
* `identifier = Word(alphanums + "_")` should be `Word(alphas + '_', alphanums + '_')`
* `identifier = Word(alphanums + "._")` should be `delimitedList(Word(alphas, alphanums + '_'), '.', combine=True)`
* `number = Word(nums + ".")` will accept `".0."`, `"."`, and `"......"` as valid numbers; use `pyparsing_common.real` or `pyparsing_common.number`
* `Literal("if")` should be `Keyword("if")` if "if" must be distinguished from "ifactor"
* `Literal("if not")` should be `Literal("if") + Literal("not")`
* `forward_expr << term1 | term2` will *not* define `forward_expr` as a `MatchFirst` of `term1` and `term2` (due to `<<` having higher operator precedence than `|`); use `forward_expr <<= term1 | term2` or `forward_expr << (term1 | term2)`


