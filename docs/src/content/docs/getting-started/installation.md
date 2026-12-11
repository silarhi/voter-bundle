---
title: Installation
description: Install the Voter Bundle in a Symfony application, and write your first voter.
sidebar:
    order: 1
---

## Requirements

- PHP 8.2+
- Symfony 6.4, 7.x or 8.x: `symfony/security-core` is the only dependency the package installs
- `symfony/framework-bundle` to register the bundle, which compiles the rules with the container. The bundle class is
  optional: see [without the bundle](#without-the-bundle)
- Optional, for the tools that would report or delete the `#[Grants]` methods:
    - `phpstan/extension-installer` registers the [PHPStan extension](/guides/phpstan/)
    - `shipmonk/dead-code-detector` needs the [usage provider](/guides/dead-code-detector/) of the bundle
    - `rector/rector` needs the [Rector set](/guides/rector/) of the bundle next to its dead-code set

## Installation

```bash
composer require silarhi/voter-bundle
```

With Flex, the bundle is registered in `config/bundles.php`. It has no configuration, no route and no recipe.

Without Flex, register the bundle:

```php
// config/bundles.php
return [
    // ...
    Silarhi\VoterBundle\VoterBundle::class => ['all' => true],
];
```

The voters are services tagged `security.voter`: with the default `config/services.yaml` (`autowire` and
`autoconfigure` on `src/`), every class extending `AbstractRuleVoter` is one.

## Your first voter

A voter extends `AbstractRuleVoter`, and declares one method per security attribute with
[`#[Grants]`](/guides/declaring-rules/):

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;

#[Grants(self::EXPORT, subjects: [Post::class, null])]
final class PostVoter extends AbstractRuleVoter
{
    public const LIST = 'post.list';
    public const SHOW = 'post.show';
    public const EDIT = 'post.edit';
    public const DELETE = 'post.delete';
    public const EXPORT = 'post.export';

    #[Grants(self::LIST)]               // no $subject: votes on a null subject only
    private function canList(): bool
    {
        return true;
    }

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

Check the attributes as with any voter:

```php
// src/Controller/PostController.php
namespace App\Controller;

use App\Entity\Post;
use App\Security\Voter\PostVoter;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class PostController extends AbstractController
{
    #[Route('/posts/{id}', name: 'post_show')]
    public function show(Post $post): Response
    {
        $this->denyAccessUnlessGranted(PostVoter::SHOW, $post);

        return $this->render('post/show.html.twig', ['post' => $post]);
    }
}
```

`$this->isGranted(PostVoter::SHOW, $post)` calls `canShow()`. `isGranted(PostVoter::SHOW)` without a post abstains: no
method is called with a subject it cannot take. `EXPORT` is a class-level grant: it has no method and is granted as
soon as the context of the voter resolves (see [context layers](/guides/context-layers/)).

Next:

- [Declaring rules](/guides/declaring-rules/): the parameters a `#[Grants]` method takes, class-level grants
- [Choosing the subjects](/guides/subjects/) of each attribute
- [Context layers](/guides/context-layers/): deny before any rule, hand the methods the logged-in user
- Keep the `#[Grants]` methods from [PHPStan](/guides/phpstan/), [the dead-code detector](/guides/dead-code-detector/)
  and [Rector](/guides/rector/)

## Without the bundle

:::note[Changed in 0.2]
Before 0.2, the package required `symfony/config`, `symfony/dependency-injection` and `symfony/http-kernel`.
:::

The voters only need `symfony/security-core`: an application without the framework, `symfony/dependency-injection` or
`symfony/http-kernel` builds them by hand, and hands them to an access decision manager.

```php
// src/bootstrap.php
use App\Security\Voter\PostVoter;
use App\Security\Voter\ProfileVoter;
use Symfony\Component\Security\Core\Authentication\Token\Storage\TokenStorage;
use Symfony\Component\Security\Core\Authorization\AccessDecisionManager;
use Symfony\Component\Security\Core\Authorization\AuthorizationChecker;

$tokenStorage = new TokenStorage(); // your authentication sets the token of the user on it
$accessDecisionManager = new AccessDecisionManager([new PostVoter(), new ProfileVoter()]);
$authorizationChecker = new AuthorizationChecker($tokenStorage, $accessDecisionManager);

// ...
$authorizationChecker->isGranted(PostVoter::SHOW, $post);
```

A voter then reads its rules by reflection on its first vote, once per class: a rule it cannot honor throws the same
[`InvalidRuleException`](/reference/errors/) there instead of failing the container build.

An application with the framework but without the bundle class gets the same: its voters work, and read their rules on
their first vote.
