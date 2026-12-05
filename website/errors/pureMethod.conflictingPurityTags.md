---
title: "pureMethod.conflictingPurityTags"
shortDescription: "Method is marked as pure or impure and also has a conditional @pure-unless-* tag."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

interface Replacer
{

	/**
	 * @param-out int $count
	 * @phpstan-impure
	 * @pure-unless-parameter-passed $count
	 */
	public function replace(string $subject, int &$count = 0): string; // ERROR: Method Replacer::replace() is marked as impure, which conflicts with @pure-unless-parameter-passed for parameter $count.

}
```

## Why is it reported?

`@phpstan-pure` and `@phpstan-impure` (including `@pure`, `@impure` and `@psalm-pure`) state that a method is unconditionally pure or impure. The `@pure-unless-callable-is-impure` and `@pure-unless-parameter-passed` tags state the opposite: the method's purity depends on what is passed in at each call site.

A docblock that contains both kinds of tags contradicts itself. Only one of them can describe the method's behaviour, so the intended contract is unclear and callers may be analysed with the wrong purity. One error is reported for each conflicting conditional tag.

Only tags written directly in the method's docblock are checked. Tags inherited from a parent class or interface do not count, so a child method can override an inherited conditional contract with `@phpstan-pure` or `@phpstan-impure`. This mirrors [`pureFunction.conflictingPurityTags`](/error-identifiers/pureFunction.conflictingPurityTags) for functions.

This rule is currently available in [Bleeding Edge](/blog/what-is-bleeding-edge) on [rule level](/user-guide/rule-levels) 2 and higher.

## How to fix it

If the method is only impure when the caller passes the out-parameter, keep the conditional tag and remove the unconditional one:

```diff-php
 	/**
 	 * @param-out int $count
-	 * @phpstan-impure
 	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```

If the method always has side effects, keep `@phpstan-impure` and remove the conditional tag:

```diff-php
 	/**
 	 * @param-out int $count
 	 * @phpstan-impure
-	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```
