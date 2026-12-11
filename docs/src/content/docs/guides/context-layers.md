---
title: Context layers
description: Deny before any rule, or hand the #[Grants] methods the logged-in user or the active profile, from abstract voters.
sidebar:
    order: 3
---

Most voters of an application start with the same checks: a logged-in user, an active profile, a subscription. With
`AbstractRuleVoter`, an abstract voter does them once, in `resolveContext()`, and its children's methods receive the
values by type.

## `resolveContext()`

`resolveContext()` runs before any rule. It returns `null` to deny, or the values the methods ask for, keyed by the
classes declared with `#[ProvidesArgument]`. Abstract voters stack them:

```php
// src/Security/Voter/AbstractLoggedInVoter.php
namespace App\Security\Voter;

use App\Entity\User;
use Silarhi\VoterBundle\Attribute\ProvidesArgument;
use Silarhi\VoterBundle\Voter\AbstractRuleVoter;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;

#[ProvidesArgument(User::class)]
abstract class AbstractLoggedInVoter extends AbstractRuleVoter
{
    protected function resolveContext(TokenInterface $token): ?array
    {
        $user = $token->getUser();
        $context = parent::resolveContext($token);

        return $user instanceof User && null !== $context ? [User::class => $user] + $context : null;
    }
}
```

```php
// src/Security/Voter/AbstractLandlordVoter.php
namespace App\Security\Voter;

use App\Entity\Organization;
use App\Security\AppContext;
use Silarhi\VoterBundle\Attribute\ProvidesArgument;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;

#[ProvidesArgument(Organization::class)]
abstract class AbstractLandlordVoter extends AbstractLoggedInVoter
{
    public function __construct(protected readonly AppContext $appContext)
    {
    }

    protected function resolveContext(TokenInterface $token): ?array
    {
        $context = parent::resolveContext($token);
        if (null === $context || !$this->appContext->hasLandlord()) {
            return null;                    // no active landlord profile: deny every attribute
        }

        return [Organization::class => $this->appContext->getLandlord()] + $context;
    }
}
```

```php
// src/Security/Voter/LeaseVoter.php
namespace App\Security\Voter;

use App\Entity\Lease;
use App\Entity\Organization;
use App\Entity\User;
use App\Security\AppContext;
use App\Security\LeaseAcl;
use Silarhi\VoterBundle\Attribute\Grants;

final class LeaseVoter extends AbstractLandlordVoter
{
    public const SHOW = 'lease.show';

    public function __construct(AppContext $appContext, private readonly LeaseAcl $acl)
    {
        parent::__construct($appContext);
    }

    #[Grants(self::SHOW)]
    private function canShow(Lease $subject, User $user, Organization $landlord): bool
    {
        return $subject->getLandlord() === $landlord && $this->acl->canRead($user, $subject);
    }
}
```

`isGranted(LeaseVoter::SHOW, $lease)` denies an anonymous user and a user without an active landlord profile before
`canShow()` runs, and hands it the `User` and the `Organization` otherwise.

The default `resolveContext()` returns `[]`: a voter without layers runs its rules for everyone. A `null` context also
denies the [class-level grants](/guides/declaring-rules/#class-level-grants): they are granted to whoever passes the
context. The context is resolved only for an attribute and a subject the voter supports, so an abstaining voter runs
no query.

## `#[ProvidesArgument]`

`#[ProvidesArgument]` declares the classes a layer adds to the context, on the voter or one of its parents. It is
repeatable, and takes a class or a list:

```php
#[ProvidesArgument([User::class, Subscription::class])]
```

The declaration lets the container check every method when it builds: a method asking for a class no layer declares
fails the build, with the list of the provided classes. `resolveContext()` supplies the values: a declared class it
does not return throws a `MissingArgumentException` when a method asks for it.

A parameter typed with an interface or a parent class gets the provided class that implements it: a method asking for
`UserInterface` gets the `User`. When several provided classes match, the build fails: type the parameter with one of
them.

`TokenInterface` and `Vote` cannot be provided: the methods already get them by type (see
[the parameters of a `#[Grants]` method](/guides/declaring-rules/#the-parameters-of-a-grants-method)).

## Shared rules

A layer can declare rules too, for every voter extending it. Its methods must be `protected`: see
[inherited rules](/guides/declaring-rules/#inherited-rules).
