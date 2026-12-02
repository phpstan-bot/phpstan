---
title: "typeAlias.shadowTemplate"
shortDescription: "Type parameter of a generic @phpstan-type alias has the same name as a @template type of the class."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

/**
 * @template T
 * @phpstan-type Pair<T> array{T, T}
 */
class Collection
{
}
```

## Why is it reported?

A [local type alias](/writing-php-code/phpdoc-types#local-type-aliases) defined with `@phpstan-type` can declare its own type parameters. Here the alias `Pair<T>` declares a type parameter named `T`, but the class already declares a `@template T`.

Inside the alias body, the alias's own parameter wins, so `T` in `array{T, T}` refers to the type argument passed to `Pair<...>`, not to the class-level template type. The class-level `T` becomes unreachable from the alias, which makes the definition confusing to read and is usually a mistake: either the alias was meant to use the class's `T`, or the parameter needs a distinct name.

The same applies to type aliases defined on traits.

## How to fix it

Rename the alias's type parameter so it does not collide with the class-level template type:

```diff-php
 <?php declare(strict_types = 1);

 /**
  * @template T
- * @phpstan-type Pair<T> array{T, T}
+ * @phpstan-type Pair<TItem> array{TItem, TItem}
  */
 class Collection
 {
 }
```

If the alias should refer to the class-level template type, remove the type parameter from the alias:

```diff-php
 <?php declare(strict_types = 1);

 /**
  * @template T
- * @phpstan-type Pair<T> array{T, T}
+ * @phpstan-type Pair array{T, T}
  */
 class Collection
 {
 }
```
