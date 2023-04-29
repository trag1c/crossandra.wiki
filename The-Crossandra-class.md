# `Crossandra`
```py
Crossandra(
    token_source: type[Enum] = Empty,
    *,
    convert_crlf: bool = True,
    ignore_whitespace: bool = False,
    ignored_characters: str = "",
    rules: list[Rule[Any] | RuleGroup] | None = None,
    suppress_unknown: bool = False
)
```
Creates a Crossandra tokenizer, takes the following arguments:
- `token_source`: an enum containing all possible tokens (defaults to an empty enum)
- `convert_crlf`: whether `\r\n` should be converted to `\n` before tokenization
- `ignored_characters`: a string of characters to ignore (defaults to "")
- `ignore_whitespace`: whether spaces, tabs, newlines etc. should be ignored (defaults to False)
- `suppress_unknown`: whether unknown token errors should be suppressed (defaults to False)
- `rules`: a list of additional rules to use

The enum takes priority over the rule list.  
The list of rules is ordered by priority (descending).

Token enums can allow a tuple of values as aliases:
```py
class MDStyle(Enum):
    BOLD = "**"
    ITALIC = ("*", "_")
    UNDERLINE = "__"
    STRIKETHROUGH = "~~"
    CODE = "`"


print(*Crossandra(MDStyle, ignore_whitespace=True).tokenize("* ** _ __"), sep="\n")
# <MDStyle.ITALIC: ('*', '_')>
# <MDStyle.BOLD: '**'>
# <MDStyle.ITALIC: ('*', '_')>
# <MDStyle.UNDERLINE: '__'>
```

## `Crossandra.tokenize`
```py
Crossandra.tokenize(self, code: str) -> list[Enum | Any]
```
Tokenizes the input string. Returns a list of tokens.

## `Crossandra.tokenize_lines`
```py
Crossandra.tokenize_lines(self, code: str) -> list[list[Enum | Any]]
```
Tokenizes the input string line by line. Returns a nested list of tokens, where
each inner list corresponds to a consecutive line of the input string.
Equivalent to `[foo.tokenize(line) for line in source.splitlines()]`.

## Fast Mode

When all tokens are of length 1 and there are no additional rules, Crossandra
will use a simpler tokenization method (the so called Fast Mode).

> **Example:** Tokenizing noisy Brainfuck code  
> *(tested on MacBook Air M1 (256/16) with pure Python wheels)*

```py
# Setup
from random import choices
from string import punctuation

program = "".join(choices(punctuation, k=...))
```

k      | Default  | Fast Mode | Speedup
:---:  | :---:    | :---:     | :---:
10     | 0.00004s | 0.00002s  | 2x
100    | 0.00016s | 0.00003s  | 5.3x
1000   | 0.0015s  | 0.00013s  | 11.5x
10000  | 0.014s   | 0.0009s   | 15.6x
100000 | 0.29s    | 0.009s    | 32.2x
