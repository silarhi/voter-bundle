<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/packagist/v/silarhi/voter-bundle?style=for-the-badge&label=stable&color=0d6efd&labelColor=1a1a2e">
        <img src="https://img.shields.io/packagist/v/silarhi/voter-bundle?style=for-the-badge&label=stable&color=0d6efd"
            alt="Latest Stable Version">
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/packagist/dt/silarhi/voter-bundle?style=for-the-badge&color=198754&labelColor=1a1a2e">
        <img src="https://img.shields.io/packagist/dt/silarhi/voter-bundle?style=for-the-badge&color=198754" alt="Total Downloads">
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/packagist/l/silarhi/voter-bundle?style=for-the-badge&color=6f42c1&labelColor=1a1a2e">
        <img src="https://img.shields.io/packagist/l/silarhi/voter-bundle?style=for-the-badge&color=6f42c1" alt="License">
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/packagist/php-v/silarhi/voter-bundle?style=for-the-badge&color=777bb4&labelColor=1a1a2e">
        <img src="https://img.shields.io/packagist/php-v/silarhi/voter-bundle?style=for-the-badge&color=777bb4" alt="PHP Version">
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/github/actions/workflow/status/silarhi/voter-bundle/continuous-integration.yml?style=for-the-badge&label=CI&color=20c997&labelColor=1a1a2e">
        <img src="https://img.shields.io/github/actions/workflow/status/silarhi/voter-bundle/continuous-integration.yml?style=for-the-badge&label=CI&color=20c997"
            alt="CI Status">
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsilarhi%2Fvoter-bundle%2Fbadges%2Fcoverage.json&style=for-the-badge&labelColor=1a1a2e">
        <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsilarhi%2Fvoter-bundle%2Fbadges%2Fcoverage.json&style=for-the-badge" alt="Coverage">
    </picture>
</p>

<h1 align="center">Voter Bundle</h1>

<p align="center">
    <strong>Symfony voters whose rules are the methods that decide them.</strong><br>
    A <code>#[Grants]</code> attribute on the method, the subject from its parameter type, the rules compiled with the container.
</p>

<p align="center">
    📖 <a href="https://voter-bundle.silarhi.dev"><strong>Documentation</strong></a>
</p>

---

## Features

- **One place per rule**: no `supports()`, no `match ($attribute)`, no list of attributes and subjects to keep in sync
- **Subjects per attribute**: the type of `$subject` tells what each attribute votes on; any other subject abstains,
  instead of reaching a method that cannot take it
- **Static analysis and refactoring aware**: PHPStan, shipmonk/dead-code-detector and Rector's dead-code set keep the
  `#[Grants]` methods, which only the voter calls
- **Context layers**: abstract voters deny before any rule, or hand the methods what they need (the logged-in user,
  the active profile…) by type
- **Compiled**: the container reads the attributes once, and fails to build on a rule it cannot honor, with a message
  that says what to change

## Requirements

- PHP 8.2+
- Symfony 6.4, 7.x or 8.x (`symfony/security-core`): the bundle class is optional, see
  [Without the bundle](https://voter-bundle.silarhi.dev/getting-started/installation/#without-the-bundle)

## Installation

```bash
composer require silarhi/voter-bundle
```

Without Symfony Flex, enable the bundle:

```php
// config/bundles.php
return [
    // ...
    Silarhi\VoterBundle\VoterBundle::class => ['all' => true],
];
```

## Quick start

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;

final class PostVoter extends AbstractRuleVoter
{
    public const SHOW = 'post.show';
    public const EDIT = 'post.edit';
    public const DELETE = 'post.delete';

    #[Grants(self::SHOW)]               // votes on a Post (or a subclass) only
    private function canShow(Post $subject): bool
    {
        return $subject->isPublished();
    }

    #[Grants(self::EDIT)]
    #[Grants(self::DELETE)]             // one method, several attributes
    private function canEdit(Post $subject, TokenInterface $token): bool
    {
        return $subject->getAuthor() === $token->getUser();
    }
}
```

`$this->isGranted(PostVoter::SHOW, $post)` calls `canShow()`. `isGranted(PostVoter::SHOW)` without a post abstains: no
method is called with a subject it cannot take.

## Documentation

Everything else is on **[voter-bundle.silarhi.dev](https://voter-bundle.silarhi.dev)**:

- [Installation](https://voter-bundle.silarhi.dev/getting-started/installation/), with or without the bundle class
- [Declaring rules](https://voter-bundle.silarhi.dev/guides/declaring-rules/) with `#[Grants]`, and
  [choosing their subjects](https://voter-bundle.silarhi.dev/guides/subjects/)
- [Context layers](https://voter-bundle.silarhi.dev/guides/context-layers/): `resolveContext()` and `#[ProvidesArgument]`
- Keeping the `#[Grants]` methods from [PHPStan](https://voter-bundle.silarhi.dev/guides/phpstan/),
  [shipmonk/dead-code-detector](https://voter-bundle.silarhi.dev/guides/dead-code-detector/) and
  [Rector](https://voter-bundle.silarhi.dev/guides/rector/)
- [Testing a voter](https://voter-bundle.silarhi.dev/guides/testing/)
- [Compiled rules](https://voter-bundle.silarhi.dev/concepts/compiled-rules/): how a vote runs, and what it costs
- Reference: [attributes](https://voter-bundle.silarhi.dev/reference/attributes/),
  [`AbstractRuleVoter`](https://voter-bundle.silarhi.dev/reference/abstract-rule-voter/),
  [bundle and extensions](https://voter-bundle.silarhi.dev/reference/services/),
  [errors](https://voter-bundle.silarhi.dev/reference/errors/)
- [Upgrading to 1.0](https://voter-bundle.silarhi.dev/upgrading/1-0/)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Release notes are in [CHANGELOG.md](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).
