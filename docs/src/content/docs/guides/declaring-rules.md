---
title: Declaring rules
description: Decide each security attribute of a voter with a #[Grants] method, or grant it on the voter class.
sidebar:
    order: 1
---

A voter extending `AbstractRuleVoter` has no `supports()` and no `voteOnAttribute()` to write: each security attribute
is decided by the method carrying its `#[Grants]`. The attribute is the string you pass to `isGranted()`, usually a
constant of the voter.

## One method per attribute

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;

final class PostVoter extends AbstractRuleVoter
{
    public const SHOW = 'post.show';

    #[Grants(self::SHOW)]
    private function canShow(Post $subject): bool
    {
        return $subject->isPublished();
    }
}
```

The method returns `bool`: `true` grants, `false` denies. It can be private, protected or public, and its name is
yours. One attribute is decided by one method: granting it twice, in two methods or in a method and on the class, fails
the container build.

A method can decide several attributes, with one `#[Grants]` per attribute or a list:

```php
// src/Security/Voter/PostVoter.php
#[Grants(self::EDIT)]
#[Grants(self::DELETE)]             // one method, several attributes
private function canEdit(Post $subject, TokenInterface $token): bool
{
    return $subject->getAuthor() === $token->getUser();
}

#[Grants([self::ARCHIVE, self::RESTORE])]
private function canArchive(Post $subject, TokenInterface $token): bool
{
    return in_array('ROLE_EDITOR', $token->getRoleNames(), true);
}
```

## The parameters of a `#[Grants]` method

The voter fills the parameters of the method, in any order:

| Parameter                   | Gets                                                          |
| --------------------------- | ------------------------------------------------------------- |
| named `$subject`            | the subject; its type tells which subjects the method takes   |
| named `$attribute`          | the security attribute (`string`)                             |
| typed `TokenInterface`      | the token                                                     |
| typed `?Vote`               | the vote, to `addReason()` (always `null` before Symfony 7.3) |
| typed with a provided class | the value `resolveContext()` returns for it                   |

The subject is matched by name, not by type, so a voter on `User` subjects can still ask for the logged-in `User`. See
[choosing the subjects](/guides/subjects/) for what each `$subject` type votes on, and
[context layers](/guides/context-layers/) for the provided classes.

`$attribute` lets one method decide several attributes differently. `?Vote` explains a decision: from Symfony 7.3, its
reasons show in the security panel of the profiler, and in the message of the `AccessDeniedException` that
`denyAccessUnlessGranted()` throws.

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Comment;
use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;
use Symfony\Component\Security\Core\Authorization\Voter\Vote;

final class PostVoter extends AbstractRuleVoter
{
    public const REPORT = 'post.report';

    #[Grants(self::REPORT)]
    private function canReport(string $attribute, Post|Comment $subject, ?Vote $vote): bool
    {
        if ($subject->isLocked()) {
            $vote?->addReason(sprintf('"%s" is closed on locked content.', $attribute));

            return false;
        }

        return true;
    }
}
```

A parameter the voter cannot fill fails the container build: a scalar other than `$attribute`, a token implementation
instead of `TokenInterface`, a non-nullable `Vote`, a class no layer provides. The [errors](/reference/errors/) page
lists them.

## Class-level grants

`#[Grants]` on the voter class grants an attribute without a method, as soon as the context of the voter resolves: its
[`resolveContext()`](/guides/context-layers/) did not deny. It has no `$subject` parameter to read its subjects from, so
it lists them in `subjects`, `null` for no subject:

```php
// src/Security/Voter/PostVoter.php
namespace App\Security\Voter;

use App\Entity\Post;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;

#[Grants(self::EXPORT, subjects: [Post::class, null])]
final class PostVoter extends AbstractRuleVoter
{
    public const EXPORT = 'post.export';

    // ...
}
```

`isGranted(PostVoter::EXPORT)` and `isGranted(PostVoter::EXPORT, $post)` are granted to whoever passes the context of
the voter; any other subject abstains. A class-level grant without `subjects` fails the build, and so does a method
grant with `subjects` (type its `$subject` parameter instead).

## Inherited rules

Rules declared in an abstract voter are inherited when their method is `protected`: the private methods of a parent are
out of reach of its children. This shares a rule between the voters of a [context layer](/guides/context-layers/):

```php
// src/Security/Voter/AbstractProfileVoter.php
namespace App\Security\Voter;

use App\Entity\Profile;
use Silarhi\VoterBundle\Attribute\Grants;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;

abstract class AbstractProfileVoter extends AbstractRuleVoter
{
    public const SHARE = 'profile.share';

    #[Grants(self::SHARE)]
    protected function canShare(Profile $profile): bool
    {
        return $profile->isShared();
    }

    // ...
}
```

A voter that grants nothing, by its methods, its class or its parents, fails the build: it extends `AbstractRuleVoter`
for nothing.
