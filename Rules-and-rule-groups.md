# `Rule`
```py
Rule[T](
    pattern: str,
    converter: Callable[[str], T] | bool = True,
    flags: RegexFlag | int = 0
)
```
Used for defining custom rules. `pattern` is a regex pattern to match (`flags`
can be supplied).  
When `converter` is a callable, it will be called with the matched substring as
the argument.  
When `True`, it will directly return the matched substring.  
When `False`, the matched substring will be excluded from output.

## `Rule.apply`
```py
Rule.apply(self, target: str) -> tuple[T | str | Ignored, int] | NotApplied
```
Checks if `target` matches the Rule's pattern. If it does, returns a tuple with
- if the Rule's converter is `False`: the `Ignored` sentinel
- if the Rule's converter is `True`: the matched substring
- otherwise: the result of calling the Rule's converter on the matched substring

and the length of the matched substring. If it doesn't, returns the `NotApplied`
sentinel.

# `RuleGroup`
```py
RuleGroup(rules: tuple[Rule[Any], ...])
```
Used for storing multiple Rules in one object. Can be constructed with a tuple
of rules or by ORing (`|`) two or more Rules.
