---
title: "pureMethod.conflictingPurityTags"
shortDescription: "Method is marked as pure or impure and also has a conditional @pure-unless-* purity tag."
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
	public function replace(string $subject, int &$count = 0): string;

}
```

## Why is it reported?

The `@pure-unless-parameter-passed` and `@pure-unless-callable-is-impure` tags make a method's purity conditional: the method is pure unless the named by-reference parameter is passed at the call site, or unless the named callable parameter is impure.

`@phpstan-pure` and `@phpstan-impure` (and their `@pure`/`@impure` variants) state that the method is unconditionally pure or impure. Using both kinds of tags in the same docblock is contradictory — the unconditional tag and the conditional tag describe different behaviour, so it is unclear which one reflects the intent.

The error is reported once for each parameter named by a conflicting `@pure-unless-*` tag. Only tags written directly in the method's docblock are considered — tags inherited from a parent class or interface do not trigger it.

This check is part of [Bleeding Edge](/blog/what-is-bleeding-edge).

## How to fix it

If the method only has side effects when the parameter is passed, remove the unconditional tag:

```diff-php
 	/**
 	 * @param-out int $count
-	 * @impure
 	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```

If the method always has side effects regardless of the arguments, remove the conditional tag:

```diff-php
 	/**
 	 * @param-out int $count
 	 * @impure
-	 * @pure-unless-parameter-passed $count
 	 */
 	public function replace(string $subject, int &$count = 0): string;
```
