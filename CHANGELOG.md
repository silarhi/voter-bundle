# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-10

### Changed

- First stable release, with the same API as 0.2.0: from 1.0 on, the bundle's releases follow
  [Semantic Versioning](https://semver.org/spec/v2.0.0.html), so a BC break waits for the next major release and a
  minor release only adds features.

## [0.2.0] - 2026-11-26

### Changed

- `symfony/config`, `symfony/dependency-injection` and `symfony/http-kernel` are no longer required: only the bundle
  class and `RegisterRulesPass` use them, and a kernel always has them (`conflict` keeps them at 6.4+). An application
  without a kernel requires `symfony/security-core` alone, and builds the voters by hand: they read their rules by
  reflection on their first vote, once per class.

## [0.1.0] - 2026-11-13

### Added

- Symfony 6.4, 7.x and 8.x support, on PHP 8.2+. A `?Vote` parameter is always `null` before Symfony 7.3, which added the `Vote` object.
- `AbstractRuleVoter`: a voter whose rules are the `#[Grants]` methods that decide them. Each security attribute votes only on the subjects its method takes, from the type of its `$subject` parameter, and abstains on the others.
- `#[Grants]` on a method (repeatable, several attributes per method) or on the voter class (granted once the context resolves, with the `subjects` it lists).
- `resolveContext()` and `#[ProvidesArgument]`: abstract voters deny before any rule, or hand the methods values by type. The methods also take the token, the `$attribute` and the `?Vote`.
- `RegisterRulesPass` compiles the rules into the container, and fails the build on a rule the voter cannot honor. In debug, editing a voter rebuilds the container.
- A PHPStan extension (`extension.neon`) keeps the private `#[Grants]` methods from being reported as unused.
- A usage provider for shipmonk/dead-code-detector (`shipmonk.neon`) keeps the `#[Grants]` methods from being reported as dead.
- A Rector set, `VoterSetList::DEAD_CODE`, keeps the dead-code set from deleting the `#[Grants]` methods or dropping their parameters: it swaps `RemoveUnusedPrivateMethodRector` and `RemoveUnusedPrivateMethodParameterRector` for Grants-aware versions.

[1.0.0]: https://github.com/silarhi/voter-bundle/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/silarhi/voter-bundle/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/silarhi/voter-bundle/releases/tag/v0.1.0
