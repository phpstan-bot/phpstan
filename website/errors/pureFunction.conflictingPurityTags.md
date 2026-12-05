---
title: "pureFunction.conflictingPurityTags"
shortDescription: "Function is marked as pure or impure and also has a conditional @pure-unless-* purity tag."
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
function transform(callable $cb, string $subject): string
{
	return $cb($subject);
}
```

## Why is it reported?

The `@pure-unless-callable-is-impure` and `@pure-unless-parameter-passed` tags make a function's purity conditional: the function is pure unless the named callable parameter is impure, or unless the named (by-reference) parameter is passed at the call site.

`@phpstan-pure` and `@phpstan-impure` (and their `@pure`/`@impure` variants) state that the function is unconditionally pure or impure. Using both kinds of tags in the same docblock is contradictory — the unconditional tag and the conditional tag describe different behaviour, so it is unclear which one reflects the intent.

The error is reported once for each parameter named by a conflicting `@pure-unless-*` tag. Only tags written directly in the function's docblock are considered.

This check is part of [Bleeding Edge](/blog/what-is-bleeding-edge).

## How to fix it

If the purity of the function depends on the callable or parameter, remove the unconditional tag:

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

If the function is always pure (for example because the parameter only accepts pure callables), remove the conditional tag and keep `@phpstan-pure`:

```diff-php
 /**
- * @param callable(string): string $cb
+ * @param pure-callable(string): string $cb
  * @phpstan-pure
- * @pure-unless-callable-is-impure $cb
  */
 function transform(callable $cb, string $subject): string
 {
 	return $cb($subject);
 }
```

If the function always has side effects, remove the conditional tag and keep `@phpstan-impure`.
