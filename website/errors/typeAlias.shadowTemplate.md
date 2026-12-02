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
 * @phpstan-type Wrapped<T> array{T}
 */
class Collection
{
}
```

## Why is it reported?

A [local type alias](/writing-php-code/phpdoc-types#local-type-aliases) defined with `@phpstan-type` can declare its own type parameters. A type alias body can also refer to the `@template` types of the class, trait, or interface where the alias is defined. When a type parameter of the alias has the same name as one of the class's template types, the alias's own parameter wins inside the alias body, just like a method-level `@template` shadows a class-level one (see [method.shadowTemplate](/error-identifiers/method.shadowTemplate)).

In the example above, `T` in `array{T}` refers to the type argument passed to `Wrapped<...>`, not to the `T` of `Collection`. Anyone reading the code can easily confuse the two, and the class template type cannot be referred to from the alias body.

## How to fix it

Rename the type parameter of the type alias:

```diff-php
 /**
  * @template T
- * @phpstan-type Wrapped<T> array{T}
+ * @phpstan-type Wrapped<TValue> array{TValue}
  */
 class Collection
 {
 }
```

If the type alias is meant to use the class template type, remove the type parameter from the alias:

```diff-php
 /**
  * @template T
- * @phpstan-type Wrapped<T> array{T}
+ * @phpstan-type Wrapped array{T}
  */
 class Collection
 {
 }
```
