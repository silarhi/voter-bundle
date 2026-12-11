---
title: Rector
description: Run Rector's dead-code set without deleting the #[Grants] methods or dropping their parameters.
sidebar:
    order: 6
---

Rector's dead-code set cannot see that the voter calls its `#[Grants]` methods. It would delete them
(`RemoveUnusedPrivateMethodRector`), and drop a `$subject` parameter the method does not read
(`RemoveUnusedPrivateMethodParameterRector`), which changes [its subjects](/guides/subjects/).

## The `VoterSetList::DEAD_CODE` set

Add the bundle's set next to the dead-code set:

```php
// rector.php
use Rector\Config\RectorConfig;
use Silarhi\VoterBundle\Rector\Set\VoterSetList;

return RectorConfig::configure()
    ->withPaths([__DIR__ . '/src', __DIR__ . '/tests'])
    ->withPreparedSets(deadCode: true)
    ->withSets([VoterSetList::DEAD_CODE]);
```

It swaps `RemoveUnusedPrivateMethodRector` and `RemoveUnusedPrivateMethodParameterRector` for Grants-aware versions,
which run the original rules everywhere but on the `#[Grants]` methods: an unused private helper is still removed, a
helper a `#[Grants]` method calls is kept.

:::caution
Do not register the Grants-aware rules without the set: it also skips the originals, which would run on their own
otherwise.
:::

The bundle's own `rector.php` uses the set, on its voters and their test fixtures.

## The Grants-aware rules

| Rule                                                                             | Replaces                                   |
| -------------------------------------------------------------------------------- | ------------------------------------------ |
| `Silarhi\VoterBundle\Rector\GrantsAwareRemoveUnusedPrivateMethodRector`          | `RemoveUnusedPrivateMethodRector`          |
| `Silarhi\VoterBundle\Rector\GrantsAwareRemoveUnusedPrivateMethodParameterRector` | `RemoveUnusedPrivateMethodParameterRector` |

Rector has no hook to skip a method by attribute: each rule makes the private `#[Grants]` methods protected, runs the
original rule (which only looks at private methods), then makes them private again. Their bodies stay in the class, so
the helpers they call are still used.

`#[Grants]` is recognized by its resolved name: imported, aliased
(`use Silarhi\VoterBundle\Attribute\Grants as Allows`) or fully qualified.
