---
title: "generics.circularDefault"
shortDescription: "Default type of a @template type refers back to the template itself, directly or through other templates."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

/**
 * @template T = U
 * @template U = T
 */
class Pair
{
}
```

## Why is it reported?

The default of a template type (the type after `=` in `@template T = Default`) is used when the type argument is not provided, for example when a class is referenced as `Pair` instead of `Pair<int, string>`. A default can refer to other templates, but when the defaults form a cycle (`T = U` and `U = T`), none of them can ever be resolved to a concrete type.

The error message shows the cycle, for example `T → U → T`.

The same check applies to `@template` tags on functions, methods, classes, interfaces and traits, to templates of `@method` tags, and to templates declared by generic `callable` and `Closure` types in PHPDoc.

## How to fix it

Break the cycle by giving at least one of the templates a default that does not depend on the others:

```diff-php
 <?php declare(strict_types = 1);

 /**
- * @template T = U
+ * @template T = int
  * @template U = T
  */
 class Pair
 {
 }
```
