---
title: Choosing the subjects
description: The type of the $subject parameter tells which subjects each security attribute votes on; the others abstain.
sidebar:
    order: 2
---

A Symfony voter answers for pairs of an attribute and a subject. With `AbstractRuleVoter`, each attribute has its own
subjects: the type of the `$subject` parameter of its method. On any other subject, the voter abstains, and the method
is never called with a value it cannot take.

## The `$subject` type

| `$subject` type              | Subjects                         |
| ---------------------------- | -------------------------------- |
| none (no `$subject`)         | `null`                           |
| `Post`                       | a `Post`, subclasses and proxies |
| `?Post`                      | a `Post` or `null`               |
| `Post\|Comment`              | either                           |
| `object` / `mixed` / untyped | any object / anything            |

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Comment;
use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;

final class PostVoter extends AbstractRuleVoter
{
    public const LIST = 'post.list';
    public const SHOW = 'post.show';
    public const DRAFT = 'post.draft';
    public const REPORT = 'post.report';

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

    #[Grants(self::DRAFT)]              // a Post, or no subject to create one
    private function canDraft(?Post $subject): bool
    {
        return null === $subject || !$subject->isPublished();
    }

    #[Grants(self::REPORT)]             // a Post or a Comment
    private function canReport(Post|Comment $subject): bool
    {
        return !$subject->isLocked();
    }
}
```

| Call                                         | Result                  |
| -------------------------------------------- | ----------------------- |
| `isGranted(PostVoter::LIST)`                 | `canList()`             |
| `isGranted(PostVoter::LIST, $post)`          | abstains                |
| `isGranted(PostVoter::SHOW, $post)`          | `canShow($post)`        |
| `isGranted(PostVoter::SHOW)`                 | abstains                |
| `isGranted(PostVoter::DRAFT)`                | `canDraft(null)`        |
| `isGranted(PostVoter::REPORT, $comment)`     | `canReport($comment)`   |
| `isGranted(PostVoter::REPORT, 'post.title')` | abstains: not an object |

When every voter abstains, the access decision manager denies, unless its `allow_if_all_abstain` option says
otherwise.

A class matches its subclasses: a Doctrine proxy of `Post` votes as a `Post`. The type can also be an interface, a
scalar (`int`, `string`…) or `array`. It cannot be an intersection, `iterable`, `callable`, `self` or a class that
does not exist: the container refuses them when it builds (see [errors](/reference/errors/)).

## Matched by name

The subject is the parameter named `$subject`, whatever its type. Other parameters are filled by type (the token, the
vote, the [provided classes](/guides/context-layers/)), so a voter on `User` subjects can still ask for the logged-in
`User`:

```php
// src/Security/Voter/UserVoter.php
namespace App\Security\Voter;

use App\Entity\User;
use Silarhi\VoterBundle\Attribute\Grants;

final class UserVoter extends AbstractLoggedInVoter
{
    public const EDIT = 'user.edit';

    #[Grants(self::EDIT)]
    private function canEdit(User $subject, User $user): bool
    {
        return $subject === $user || $user->isAdmin();
    }
}
```

`AbstractLoggedInVoter` provides the logged-in `User`: see [context layers](/guides/context-layers/).

Rector's dead-code set drops a `$subject` parameter the method does not read, which changes the subjects it votes on:
add the [Rector set](/guides/rector/) of the bundle.

## Class-level grants

A [class-level grant](/guides/declaring-rules/#class-level-grants) has no method, so it lists its subjects:
`#[Grants(self::EXPORT, subjects: [Post::class, null])]` votes on a `Post` or no subject. Each entry is a class, an
interface or `null`.
