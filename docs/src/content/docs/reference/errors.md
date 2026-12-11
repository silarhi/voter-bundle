---
title: Errors
description: The rules the Voter Bundle refuses when the container builds, and the exceptions it throws.
sidebar:
    order: 4
---

## Errors at build time

The container refuses (or the first vote, [without the bundle](/getting-started/installation/#without-the-bundle)),
with a message naming the method and what to change:

- a method that is static or does not return `bool`;
- a parameter it cannot fill: a scalar other than `$attribute`, a token implementation instead of `TokenInterface`, a
  non-nullable `Vote`, a class no layer provides, an ambiguous one (an interface or a parent class matching several
  provided classes);
- a parameter asked twice, a variadic parameter, an `$attribute` parameter typed with anything but `string`;
- a `$subject` typed with an intersection, `iterable` or an unknown class (or `callable`, `void`, `never`, `true`,
  `false`, `self`, `static`, `parent`);
- an attribute granted twice, in two methods or in a method and on the class;
- a class-level grant without `subjects`, a method grant with `subjects`, or `subjects` listing a class that does not
  exist;
- a `#[ProvidesArgument]` naming a class that does not exist, `TokenInterface` or `Vote`;
- a voter that grants nothing.

`#[Grants]` and `#[ProvidesArgument]` also refuse, when the attribute is read: an empty attribute, an empty list of
attributes, an empty `subjects` list, an empty list of classes.

A refused rule looks like this, for a `LeaseVoter` extending `AbstractLoggedInVoter` only:

```text
The parameter $landlord of App\Security\Voter\LeaseVoter::canShow() asks for App\Entity\Organization, which the voter
does not provide: declare it with #[ProvidesArgument] on the voter or a parent, and return it from resolveContext().
Provided: App\Entity\User. Name the parameter $subject if it is the subject.
```

## Exceptions

The exceptions of the bundle are in the `Silarhi\VoterBundle\Exception` namespace, and implement its
`ExceptionInterface`.

| Exception                  | Extends          | Thrown when                                                                                          |
| -------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------- |
| `InvalidRuleException`     | `LogicException` | A `#[Grants]` or `#[ProvidesArgument]` cannot be honored (container build, or first vote without it) |
| `MissingArgumentException` | `LogicException` | `resolveContext()` returned no value for a class declared with `#[ProvidesArgument]`                 |

A `MissingArgumentException` is thrown during the vote, when a method asks for the class:

```text
App\Security\Voter\LeaseVoter::canShow() asks for App\Entity\Organization, but App\Security\Voter\LeaseVoter::resolveContext()
returned none: return it under the "App\Entity\Organization" key.
```
