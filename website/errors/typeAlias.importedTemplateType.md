---
title: "typeAlias.importedTemplateType"
shortDescription: "Imported type alias refers to a template type of the class it is imported from."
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
class Importer
{
	/** @param TList $items */
	public function process(array $items): void
	{
	}
}
```

## Why is it reported?

The type alias `TList` is defined as `list<T>`, where `T` is a template type of `Collection`. Inside `Collection`, `T` stands for whatever type the collection is parameterized with. When the alias is imported into another class with `@phpstan-import-type`, there is no `Collection<...>` instance to take `T` from, so `T` resolves to its bound. In the example above, `TList` in `Importer` means `list<object>`, which is probably not what the author intended.

This check is currently available in [bleeding edge](/blog/what-is-bleeding-edge).

## How to fix it

Define the alias in the importing class with a concrete type:

```diff-php
 /**
- * @phpstan-import-type TList from Collection
+ * @phpstan-type TList list<\stdClass>
  */
 class Importer
 {
 	/** @param TList $items */
 	public function process(array $items): void
 	{
 	}
 }
```

If the importing class should be generic too, declare its own template and define the alias there:

```diff-php
 /**
- * @phpstan-import-type TList from Collection
+ * @template T of object
+ * @phpstan-type TList list<T>
  */
 class Importer
 {
 	/** @param TList $items */
 	public function process(array $items): void
 	{
 	}
 }
```

If the alias does not need to be generic, define it in the source class without referring to the template:

```diff-php
 /**
  * @template T of object
- * @phpstan-type TList list<T>
+ * @phpstan-type TList list<object>
  */
 class Collection
 {
 }
```
