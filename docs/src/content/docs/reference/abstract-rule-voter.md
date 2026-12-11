---
title: AbstractRuleVoter
description: The methods of AbstractRuleVoter, the base class of the voters whose rules are #[Grants] methods.
sidebar:
    order: 2
---

`Silarhi\VoterBundle\Voter\AbstractRuleVoter` extends Symfony's
[`Voter`](https://symfony.com/doc/current/security/voters.html). A voter extends it, and declares its rules with
[`#[Grants]`](/reference/attributes/#grants).

| Method                                                                                                | Visibility           | Description                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `resolveContext(TokenInterface $token): ?array`                                                       | `protected`          | Runs before any rule: `null` denies, or the values of the provided classes, keyed by class. Returns `[]` by default. Override it, and add to `parent::resolveContext()` |
| `supportsAttribute(string $attribute): bool`                                                          | `public`, `final`    | Whether the voter has a rule for the attribute                                                                                                                          |
| `supportsType(string $subjectType): bool`                                                             | `public`, `final`    | Whether a rule takes subjects of the type, as `get_debug_type()` names it                                                                                               |
| `supports(string $attribute, mixed $subject): bool`                                                   | `protected`, `final` | Whether the rule of the attribute takes the subject                                                                                                                     |
| `voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token, ?Vote $vote = null): bool` | `protected`, `final` | Resolves the context, then grants a class-level rule or calls the method                                                                                                |
| `setRules(array $rules): void`                                                                        | `public`, `final`    | Internal: the container calls it with the rules `RegisterRulesPass` compiled                                                                                            |

`resolveContext()` returns `array<class-string, object>|null`. Its keys are the classes declared with
[`#[ProvidesArgument]`](/reference/attributes/#providesargument); a method asking for one it did not return throws a
[`MissingArgumentException`](/reference/errors/#exceptions).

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
        $context = parent::resolveContext($token);
        $user = $token->getUser();

        return null === $context || !$user instanceof User ? null : [User::class => $user] + $context;
    }
}
```

The other methods are `final`: the rules replace them. To vote differently, write a plain Symfony `Voter`.
