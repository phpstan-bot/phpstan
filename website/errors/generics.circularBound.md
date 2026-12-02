---
title: "generics.circularBound"
shortDescription: "Bound of a @template type refers back to the template itself, directly or through other templates."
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

The bound of a template type (the type after `of` in `@template T of Bound`) limits which types the template can be replaced with. When the bound refers back to the template itself, either directly (`@template T of T`) or through a chain of other templates (`A of B`, `B of A`), the bound never resolves to a concrete type. The constraint is meaningless and the template cannot be resolved properly.

The error message shows the cycle, for example `A → B → A`.

The same check applies to `@template` tags on functions, methods, classes, interfaces and traits, to templates of `@method` tags, and to templates declared by generic `callable` and `Closure` types in PHPDoc (e.g. `callable<A of B, B of A>(A): B`).

## How to fix it

Break the cycle by giving at least one of the templates a bound that does not depend on the others:

```diff-php
 <?php declare(strict_types = 1);

 /**
- * @template A of B
+ * @template A of object
  * @template B of A
  * @param A $a
  * @param B $b
  */
 function doFoo($a, $b): void
 {
 }
```

If the bound is not needed, remove it:

```diff-php
 <?php declare(strict_types = 1);

 /**
  * @template A of B
- * @template B of A
+ * @template B
  * @param A $a
  * @param B $b
  */
 function doFoo($a, $b): void
 {
 }
```
