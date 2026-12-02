---
title: "arrayKey.shadowTemplate"
shortDescription: "Template declared by an array key in a PHPDoc type shadows a template type that is already in scope."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

class Config
{
	/**
	 * @template K of string
	 * @param array<K of 'a'|'b', list<K>> $values
	 */
	public function set(array $values): void
	{
	}
}
```

## Why is it reported?

The key of a general array (`array<K of ..., V>`, `non-empty-array<K of ..., V>`), of a `class-string-map<T of ..., V>`, or of the extra keys in an unsealed array shape (`array{a: int, ...<K of ..., V>}`) can declare its own template type. The value type can then refer to the specific key being accessed. See [PHPDoc Types](/writing-php-code/phpdoc-types#general-arrays) for details.

When such a key template uses the same name as a template type already in scope -- a `@template` of the enclosing function, method, or class, or a template of an enclosing generic callable or array key -- the new template hides the outer one. Every reference to the name inside the array type then means the key template, not the outer `@template`, which is almost never intended and makes the PHPDoc confusing to read.

In the example above, the method declares `@template K of string` and the array key declares another `K of 'a'|'b'`. The `list<K>` value type refers to the key template, not to the method template.

## How to fix it

Rename the template declared by the array key so it does not collide with the template in scope:

```diff-php
 <?php declare(strict_types = 1);

 class Config
 {
 	/**
 	 * @template K of string
-	 * @param array<K of 'a'|'b', list<K>> $values
+	 * @param array<Key of 'a'|'b', list<Key>> $values
 	 */
 	public function set(array $values): void
 	{
 	}
 }
```

If the array was meant to use the outer template instead of declaring a new one, drop the `of` bound from the key so it refers to the existing template:

```diff-php
 	/**
 	 * @template K of string
-	 * @param array<K of 'a'|'b', list<K>> $values
+	 * @param array<K, list<K>> $values
 	 */
```

The same applies to generic callables; see [callable.shadowTemplate](/error-identifiers/callable.shadowTemplate).
