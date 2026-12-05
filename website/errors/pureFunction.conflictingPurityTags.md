---
title: "pureFunction.conflictingPurityTags"
shortDescription: "Function is marked as pure or impure and at the same time has a @pure-unless-* tag that makes its purity conditional."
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

The `@pure-unless-callable-is-impure` and `@pure-unless-parameter-passed` tags describe *conditional* purity: the function is pure, except when the passed callable is impure, or except when an argument is passed for a by-reference out-parameter. The `@phpstan-pure` / `@pure` and `@phpstan-impure` / `@impure` tags describe *unconditional* purity.

A docblock that contains both makes contradictory claims. With `@phpstan-pure`, the conditional tag is pointless — or the function is not actually always pure. With `@phpstan-impure`, the conditional tag claims the function can be pure while the other tag says it never is. Only the function's own docblock is checked.

This rule is currently available in [bleeding edge](/blog/what-is-bleeding-edge) on level 2 and higher.

## How to fix it

If the function's purity depends on the callable or on the out-parameter, remove the unconditional tag:

```diff-php
 /**
  * @param callable(string): string $cb
- * @phpstan-pure
  * @pure-unless-callable-is-impure $cb
  */
 function transform(callable $cb, string $subject): string
 {
 	return $cb($subject);
 }
```

If the function is unconditionally pure or impure regardless of its arguments, remove the conditional tag instead:

```diff-php
 /**
  * @param callable(string): string $cb
  * @phpstan-impure
- * @pure-unless-callable-is-impure $cb
  */
 function transform(callable $cb, string $subject): string
```
