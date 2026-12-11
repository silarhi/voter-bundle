---
title: Bundle and extensions
description: What the Voter Bundle registers in the container, and the files and classes it ships for PHPStan, shipmonk/dead-code-detector and Rector.
sidebar:
    order: 3
---

## Configuration

The bundle has no configuration, no route and no service of its own: your voters are the services.

## The bundle class

`Silarhi\VoterBundle\VoterBundle` registers one compiler pass, and needs `symfony/dependency-injection`,
`symfony/config` and `symfony/http-kernel`, which a Symfony kernel has. Without it, the voters read their rules by
reflection: see [without the bundle](/getting-started/installation/#without-the-bundle).

| Class                                                       | Description                                                                                                                          |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `Silarhi\VoterBundle\DependencyInjection\RegisterRulesPass` | Compiles the rules of every `security.voter` service extending `AbstractRuleVoter` into a `setRules()` call. Skips abstract services |

| Tag              | Description                                                                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `security.voter` | `RegisterRulesPass::VOTER_TAG`. Symfony's tag of the voters, which autoconfiguration adds to every `VoterInterface`: the bundle adds no tag of its own |

See [compiled rules](/concepts/compiled-rules/).

## Static analysis and Rector

| File or class                                                                    | For                                                                  | Registered                                                                     |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `extension.neon`                                                                 | [PHPStan](/guides/phpstan/)                                          | By phpstan/extension-installer (`extra.phpstan.includes`), or included by hand |
| `Silarhi\VoterBundle\PHPStan\GrantsMethodExtension`                              | PHPStan: tagged `phpstan.methods.alwaysUsedMethodExtension`          | By `extension.neon`                                                            |
| `shipmonk.neon`                                                                  | [shipmonk/dead-code-detector](/guides/dead-code-detector/)           | Included by hand: `vendor/silarhi/voter-bundle/shipmonk.neon`                  |
| `Silarhi\VoterBundle\PHPStan\GrantsMemberUsageProvider`                          | The detector: tagged `shipmonk.deadCode.memberUsageProvider`         | By `shipmonk.neon`                                                             |
| `Silarhi\VoterBundle\Rector\Set\VoterSetList::DEAD_CODE`                         | [Rector](/guides/rector/): the path of `config/rector/dead-code.php` | `->withSets([VoterSetList::DEAD_CODE])`                                        |
| `Silarhi\VoterBundle\Rector\GrantsAwareRemoveUnusedPrivateMethodRector`          | Rector: replaces `RemoveUnusedPrivateMethodRector`                   | By the set                                                                     |
| `Silarhi\VoterBundle\Rector\GrantsAwareRemoveUnusedPrivateMethodParameterRector` | Rector: replaces `RemoveUnusedPrivateMethodParameterRector`          | By the set                                                                     |
