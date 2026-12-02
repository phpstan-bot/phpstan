---
title: "generics.circularBound"
shortDescription: "Template type bound refers back to the template itself, directly or through other templates."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

/**
 * @template A of B
 * @template B of A
 * @param A $a
 * @param B $b
 */
function doFoo($a, $b): void
{
}
```

## Why is it reported?

The bound of a template type (`@template T of Bound`) restricts which types the template can stand for. A bound can refer to another template, but the chain of bounds must eventually end in a concrete type. In the example above, `A` is bounded by `B` and `B` is bounded by `A`, forming the cycle `A → B → A`. A template bounded by itself (`@template T of T`) is the shortest such cycle.

A circular bound does not describe any actual type, so the templates cannot be resolved and the PHPDoc carries no useful constraint.

The error is reported for `@template` tags on classes, interfaces, traits, functions, methods, and `@method` tags, as well as for templates of generic `callable` and `Closure` types in PHPDoc tags like `@param`, `@return`, `@var`, and `@property`, for example `callable<A of B, B of A>(A): B`.

## How to fix it

Break the cycle by giving at least one of the templates a bound that does not refer back:

```diff-php
 /**
- * @template A of B
- * @template B of A
+ * @template A of B
+ * @template B of \Countable
  * @param A $a
  * @param B $b
  */
 function doFoo($a, $b): void
 {
 }
```

If the templates are not actually related, remove the bounds that refer to other templates:

```diff-php
 /**
- * @template T of T
+ * @template T
  * @param T $t
  */
 function doFoo($t): void
 {
 }
```

Learn more about [generics](/blog/generics-in-php-using-phpdocs) and [template type bounds](/blog/generics-by-examples).
