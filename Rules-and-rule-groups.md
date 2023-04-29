# `Rule`
```py
Rule[T](
    pattern: str,
    converter: Callable[[str], T] | None = None,
    *,
    flags: RegexFlag | int = 0,
    ignore: bool = False
)
```
Used for defining custom rules. `pattern` is a regex pattern to match (`flags` can be supplied).  
A `converter` can be supplied and will be called with the matched substring as the argument (defaults to None, returning the matched string directly).  
When `ignore` is True, the matched substring will be excluded from output.

## `Rule.apply`
```py
Rule.apply(self, target: str) -> tuple[T | str | Ignored, int] | NotApplied
```
Checks if `target` matches the Rule's pattern. If it does, returns a tuple with
- if `ignore=True`: the `Ignored` sentinel
- if `converter=None`: the matched substring
- otherwise: the result of calling the Rule's converter on the matched substring

and the length of the matched substring. If it doesn't, returns the `NotApplied`
sentinel.

# `RuleGroup`
```py
RuleGroup(rules: tuple[Rule[Any], ...])
```
Used for storing multiple Rules in one object. Can be constructed by passing in a tuple of rules or by ORing (`|`) two or more Rules.
