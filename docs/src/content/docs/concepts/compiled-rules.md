---
title: Compiled rules
description: How the Voter Bundle reads the #[Grants] attributes once, when the container builds, and what a vote costs.
sidebar:
    order: 1
---

## When the container builds

The bundle registers a compiler pass, `RegisterRulesPass`. For every service tagged `security.voter` whose class
extends `AbstractRuleVoter`, it reads the `#[Grants]` and `#[ProvidesArgument]` attributes of the class and its
parents, checks every method, and adds a `setRules()` call to the service with the rules as plain arrays.

A rule the voter cannot honor fails the build, with a message naming the method and what to change: see
[errors](/reference/errors/). A mistake in a voter shows on the next page you load in development, or in the
`cache:warmup` of your deployment, not on the request that reaches the voter.

## Performance

The rules are read when the container builds and dumped into it as plain arrays: a request reads no attribute, and
answers `supportsAttribute()` / `supportsType()` from those arrays. Calling a rule's private method is one
`ReflectionMethod::invokeArgs()`. In debug, editing a voter rebuilds the container, private methods included. A voter
built without the container (`new PostVoter()` in a unit test) reads its rules by reflection once per class.

The container tracks the public and protected methods of a class only: the pass adds the file of each voter, and of
each of its parents below `AbstractRuleVoter`, to the resources of the container, so that editing a private
`#[Grants]` method rebuilds it too.

## How a vote runs

The access decision manager asks each voter, for an attribute and a subject:

1. `supportsAttribute($attribute)`: does the voter have a rule for the attribute? The manager caches the answer.
2. `supportsType($subjectType)`: does any rule take a subject of this type? Cached too.
3. `supports($attribute, $subject)`: does the rule of this attribute take this subject? Otherwise, the voter abstains.
4. `voteOnAttribute()`: `resolveContext()` runs, and denies on `null`. A class-level grant is granted; a method gets
   its arguments, and its `bool` decides.

The first three answer from the rules, without running any of your code: a voter whose attribute or subject does not
match costs an array lookup.

## Without the container

Without the bundle class, nothing compiles the rules: each voter class reads them by reflection on its first vote,
validates them the same way, and keeps them for the other instances of the class. See
[without the bundle](/getting-started/installation/#without-the-bundle).
