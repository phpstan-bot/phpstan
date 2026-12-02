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
	public function doFoo(array $values): void
	{
	}
}
```

## Why is it reported?

An array type in PHPDoc can declare its own template type through the key, for example `array<K of 'a'|'b', list<K>>`. The `K` declared this way is local to the array type and is bound separately for each key of the array.

In the example above, the method already declares `@template K`. The array key declares another template with the same name `K`, which hides the method's template inside the array type. Every `K` inside the array type then refers to the array key template, not the method template, so it is unclear which one the author meant.

The error is also reported when the array key template has the same name as a template of the enclosing class, or of an enclosing generic callable or array type.

## How to fix it

Rename the template declared by the array key so it does not collide with templates that are already in scope:

```diff-php
 <?php declare(strict_types = 1);

 class Config
 {
 	/**
 	 * @template K of string
-	 * @param array<K of 'a'|'b', list<K>> $values
+	 * @param array<TKey of 'a'|'b', list<TKey>> $values
 	 */
 	public function doFoo(array $values): void
 	{
 	}
 }
```

If the array type was meant to refer to the method template, use the template as a plain key type instead of declaring a new one:

```diff-php
 <?php declare(strict_types = 1);

 class Config
 {
 	/**
 	 * @template K of string
-	 * @param array<K of 'a'|'b', list<K>> $values
+	 * @param array<K, list<K>> $values
 	 */
 	public function doFoo(array $values): void
 	{
 	}
 }
```
