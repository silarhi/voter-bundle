---
title: Attributes
description: The #[Grants] and #[ProvidesArgument] attributes, the parameters of a #[Grants] method and the subject types.
sidebar:
    order: 1
---

## `#[Grants]`

`Silarhi\VoterBundle\Attribute\Grants` grants security attributes. On a method of an `AbstractRuleVoter`, the method
decides them; on the voter class, they are granted as soon as the context of the voter resolves. It is repeatable. See
[declaring rules](/guides/declaring-rules/).

| Argument    | Type                             | Default | Description                                                                                                  |
| ----------- | -------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `attribute` | `string\|list<string>`           |         | The security attribute(s), as passed to `isGranted()`. Required, not empty                                   |
| `subjects`  | `list<class-string\|null>\|null` | `null`  | On a class only, and required there: the classes it votes on, `null` for no subject. Not allowed on a method |

```php
#[Grants(self::SHOW)]
#[Grants([self::EDIT, self::DELETE])]
#[Grants(self::EXPORT, subjects: [Post::class, null])] // on the class
```

An empty attribute, an empty list of attributes or an empty `subjects` list throws an
[`InvalidRuleException`](/reference/errors/) when the attribute is read.

### The parameters of a `#[Grants]` method

The method is not static and returns `bool`: `true` grants, `false` denies. Its parameters, in any order, are:

| Parameter                   | Gets                                                          |
| --------------------------- | ------------------------------------------------------------- |
| named `$subject`            | the subject; its type tells which subjects the method takes   |
| named `$attribute`          | the security attribute (`string`)                             |
| typed `TokenInterface`      | the token                                                     |
| typed `?Vote`               | the vote, to `addReason()` (always `null` before Symfony 7.3) |
| typed with a provided class | the value `resolveContext()` returns for it                   |

The subject is matched by name, not by type, so a voter on `User` subjects can still ask for the logged-in `User`.
Each parameter appears once; none is variadic.

### `$subject` types

| `$subject` type              | Subjects                         |
| ---------------------------- | -------------------------------- |
| none (no `$subject`)         | `null`                           |
| `Post`                       | a `Post`, subclasses and proxies |
| `?Post`                      | a `Post` or `null`               |
| `Post\|Comment`              | either                           |
| `object` / `mixed` / untyped | any object / anything            |

An interface matches its implementations; `int`, `float`, `string`, `bool` and `array` match their values. An
intersection, `iterable`, `callable`, `void`, `never`, `true`, `false`, `self`, `static`, `parent` or a class that does
not exist is refused. See [choosing the subjects](/guides/subjects/).

## `#[ProvidesArgument]`

`Silarhi\VoterBundle\Attribute\ProvidesArgument` declares the classes a voter, or an abstract voter its children
extend, hands to the `#[Grants]` methods: `resolveContext()` returns their values, keyed by these classes. It goes on a
class, and is repeatable. See [context layers](/guides/context-layers/).

| Argument | Type                               | Default | Description                                                 |
| -------- | ---------------------------------- | ------- | ----------------------------------------------------------- |
| `class`  | `class-string\|list<class-string>` |         | The class(es) or interface(s) provided. Required, not empty |

```php
#[ProvidesArgument(User::class)]
#[ProvidesArgument([Organization::class, Subscription::class])]
```

A class that does not exist, `TokenInterface` or `Vote` (the methods already get them by type) fails the build.
