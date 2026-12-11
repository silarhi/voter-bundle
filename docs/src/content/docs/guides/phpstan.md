---
title: PHPStan
description: Keep PHPStan from reporting the private #[Grants] methods as unused, with the extension of the bundle.
sidebar:
    order: 4
---

PHPStan reports a private method nothing calls as unused (`method.unused`). The private `#[Grants]` methods are called
by `AbstractRuleVoter`, through reflection: the bundle ships a PHPStan extension that tells PHPStan so.

## With phpstan/extension-installer

With [phpstan/extension-installer](https://github.com/phpstan/extension-installer), the bundle's extension is
registered on its own: there is nothing to configure.

```bash
composer require --dev phpstan/extension-installer
```

## Without the installer

Include `vendor/silarhi/voter-bundle/extension.neon`:

```yaml
# phpstan.neon
includes:
    - vendor/silarhi/voter-bundle/extension.neon
```

## What it covers

`extension.neon` registers `GrantsMethodExtension`, an always-used method extension: a method of an
`AbstractRuleVoter` subclass carrying a `#[Grants]` is always used. A private helper the `#[Grants]` methods call is
used through them; one nothing calls is still reported.

It covers PHPStan's own unused-method rule. [shipmonk/dead-code-detector](/guides/dead-code-detector/) has its own
analysis, and needs the usage provider of the bundle.
