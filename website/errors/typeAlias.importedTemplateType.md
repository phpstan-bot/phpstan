---
title: "typeAlias.importedTemplateType"
shortDescription: "Imported type alias refers to a class template type, which resolves to its bound in the importing class."
ignorable: true
---

## Code example

```php
<?php declare(strict_types = 1);

/**
 * @template T of object
 * @phpstan-type TList list<T>
 */
class Collection
{
}

/**
 * @phpstan-import-type TList from Collection
 */
class Importer // error: TList refers to template type T of Collection
{
}
```

## Why is it reported?

A [local type alias](/writing-php-code/phpdoc-types#local-type-aliases) defined with `@phpstan-type` can refer to the template types of the class that declares it. Inside that class, `T` stands for whatever type the class was instantiated with.

When the alias is imported into another class with `@phpstan-import-type`, there is no instance of the original class and no type argument for its template. The template is replaced with its bound instead. In the example above, `TList` in `Importer` means `list<object>`, not a list of some specific type. This is rarely what the author of the import expects and silently loses type information.

This check is part of [bleeding edge](/blog/what-is-bleeding-edge).

## How to fix it

Define the alias with a concrete type in the importing class instead of importing it:

```diff-php
 /**
- * @phpstan-import-type TList from Collection
+ * @phpstan-type TList list<\stdClass>
  */
 class Importer
 {
 }
```

If the bound is really the intended type, define a separate alias in the original class that does not use the template, and import that one:

```diff-php
 /**
  * @template T of object
  * @phpstan-type TList list<T>
+ * @phpstan-type ObjectList list<object>
  */
 class Collection
 {
 }

 /**
- * @phpstan-import-type TList from Collection
+ * @phpstan-import-type ObjectList from Collection
  */
 class Importer
 {
 }
```
