---
title: "pureFunction.conflictingPurityTags"
shortDescription: "Function is marked as pure or impure and also has a conditional @pure-unless-* tag."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

/**
 * @param callable(string): string $cb
 * @phpstan-pure
 * @pure-unless-callable-is-impure $cb
 */
function transform(callable $cb, string $subject): string // ERROR: Function transform() is marked as pure, which conflicts with @pure-unless-callable-is-impure for parameter $cb.
{
	return $cb($subject);
}
```

## Why is it reported?

`@phpstan-pure` and `@phpstan-impure` (including `@pure`, `@impure` and `@psalm-pure`) state that a function is unconditionally pure or impure. The `@pure-unless-callable-is-impure` and `@pure-unless-parameter-passed` tags state the opposite: the function's purity depends on what is passed in at each call site.

A docblock that contains both kinds of tags contradicts itself. Only one of them can describe the function's behaviour, so the intended contract is unclear and callers may be analysed with the wrong purity.

Only tags written directly in the function's docblock are checked.

This rule is currently available in [Bleeding Edge](/blog/what-is-bleeding-edge) on [rule level](/user-guide/rule-levels) 2 and higher.

## How to fix it

If the function's purity depends on the callable it receives, keep the conditional tag and remove the unconditional one:

```diff-php
 /**
  * @param callable(string): string $cb
- * @phpstan-pure
  * @pure-unless-callable-is-impure $cb
  */
 function transform(callable $cb, string $subject): string
```

If the function is always pure, require a pure callable and drop the conditional tag:

```diff-php
 /**
- * @param callable(string): string $cb
+ * @param pure-callable(string): string $cb
  * @phpstan-pure
- * @pure-unless-callable-is-impure $cb
  */
 function transform(callable $cb, string $subject): string
```

If the function always has side effects, keep `@phpstan-impure` and remove the conditional tag:

```diff-php
 /**
  * @param-out int $count
  * @phpstan-impure
- * @pure-unless-parameter-passed $count
  */
 function replace(string $subject, int &$count = 0): string
```
