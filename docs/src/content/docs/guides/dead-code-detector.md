---
title: Dead-code detector
description: Keep shipmonk/dead-code-detector from reporting the #[Grants] methods as dead, with the usage provider of the bundle.
sidebar:
    order: 5
---

[shipmonk/dead-code-detector](https://github.com/shipmonk-rnd/dead-code-detector) reports the methods nothing calls,
private, protected and public ones alike. The `#[Grants]` methods are called by `AbstractRuleVoter`, through
reflection: the detector reports them as dead (`shipmonk.deadMethod`).

The bundle ships a usage provider for it. Include it next to the detector, by hand: it needs the detector installed, so
phpstan/extension-installer does not register it with the [PHPStan extension](/guides/phpstan/).

```yaml
# phpstan.neon
includes:
    - vendor/silarhi/voter-bundle/shipmonk.neon
```

`shipmonk.neon` registers `GrantsMemberUsageProvider`, tagged `shipmonk.deadCode.memberUsageProvider`: every method of
an `AbstractRuleVoter` subclass carrying a `#[Grants]` is used, with the note "Called by AbstractRuleVoter for its
#[Grants]". The helpers those methods call are used through them.
