---
title: "pureMethod.conflictingPurityTags"
shortDescription: "Method is marked as pure or impure and at the same time has a @pure-unless-* tag that makes its purity conditional."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

interface Replacer
{

	/**
	 * @param-out int $count
	 * @impure
	 * @pure-unless-parameter-passed $count
	 */
	public function replace(string $subject, int &$count = 0): string; // ERROR: Method Replacer::replace() is marked as impure, which conflicts with @pure-unless-parameter-passed for parameter $count.

}
```

## Why is it reported?

The `@pure-unless-parameter-passed` and `@pure-unless-callable-is-impure` tags describe *conditional* purity: the method is pure, except when an argument is passed for a by-reference out-parameter, or except when the passed callable is impure. The `@phpstan-pure` / `@pure` and `@phpstan-impure` / `@impure` tags describe *unconditional* purity.

A docblock that contains both makes contradictory claims. With `@impure`, the conditional tag claims the method can be pure while the other tag says it never is. With `@phpstan-pure`, the conditional tag is pointless — or the method is not actually always pure.

Only the method's own docblock is checked. Tags inherited from a parent class or interface, and purity declared on the class, do not trigger this error.

This rule is currently available in [bleeding edge](/blog/what-is-bleeding-edge) on level 2 and higher.

## How to fix it

If the method's purity depends on whether the out-parameter is passed, remove the unconditional tag:

```diff-php
 	/**
 	 * @param-out int $count
-	 * @impure
 	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```

If the method is always impure regardless of its arguments, remove the conditional tag instead:

```diff-php
 	/**
 	 * @param-out int $count
 	 * @impure
-	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```
