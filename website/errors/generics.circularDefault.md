---
title: "generics.circularDefault"
shortDescription: "Template type default refers back to the template itself, directly or through other templates."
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

A template type can have a default (`@template T = Default`) that is used when the type argument is not provided, for example when writing `Pair` instead of `Pair<int, string>`. A default can refer to another template -- even one declared later -- but the chain of defaults must eventually end in a concrete type.

In the example above, the default of `T` is `U` and the default of `U` is `T`, forming the cycle `T → U → T`. When neither type argument is given, there is no way to determine what either template should resolve to.

The error is reported for `@template` tags on classes, interfaces, traits, functions, methods, and `@method` tags, as well as for templates of generic `callable` and `Closure` types in PHPDoc tags like `@param`, `@return`, `@var`, and `@property`.

## How to fix it

Give at least one template in the cycle a concrete default:

```diff-php
 /**
  * @template T = U
- * @template U = T
+ * @template U = int
  */
 class Pair
 {
 }
```

Or remove the default from the template that should always be specified explicitly. Note that a template without a default cannot follow a template that has one, so the order of the tags may need to change:

```diff-php
 /**
- * @template T = U
- * @template U = T
+ * @template U
+ * @template T = U
  */
 class Pair
 {
 }
```
