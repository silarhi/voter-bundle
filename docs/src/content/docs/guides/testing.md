---
title: Testing a voter
description: Unit test an AbstractRuleVoter without the container, from a token and a subject.
sidebar:
    order: 7
---

A voter built with `new` works without the container: it reads its rules by reflection on its first vote, once per
class. Unit test it through `vote()`, the method the access decision manager calls:

```php
// tests/Security/Voter/PostVoterTest.php
namespace App\Tests\Security\Voter;

use App\Entity\Post;
use App\Entity\User;
use App\Security\Voter\PostVoter;
use PHPUnit\Framework\TestCase;
use Symfony\Component\Security\Core\Authentication\Token\NullToken;
use Symfony\Component\Security\Core\Authentication\Token\UsernamePasswordToken;
use Symfony\Component\Security\Core\Authorization\Voter\VoterInterface;

final class PostVoterTest extends TestCase
{
    public function testTheAuthorEditsTheirPost(): void
    {
        $author = new User('alice@example.com');
        $post = new Post(author: $author);
        $token = new UsernamePasswordToken($author, 'main', $author->getRoles());

        self::assertSame(VoterInterface::ACCESS_GRANTED, (new PostVoter())->vote($token, $post, [PostVoter::EDIT]));
    }

    public function testAnotherUserCannotEditThePost(): void
    {
        $post = new Post(author: new User('alice@example.com'));
        $reader = new User('bob@example.com');
        $token = new UsernamePasswordToken($reader, 'main', $reader->getRoles());

        self::assertSame(VoterInterface::ACCESS_DENIED, (new PostVoter())->vote($token, $post, [PostVoter::EDIT]));
    }

    public function testEditAbstainsWithoutAPost(): void
    {
        self::assertSame(VoterInterface::ACCESS_ABSTAIN, (new PostVoter())->vote(new NullToken(), null, [PostVoter::EDIT]));
    }
}
```

A rule the voter cannot honor throws an [`InvalidRuleException`](/reference/errors/) on the first vote, as the
container build would: a test of each voter also checks its rules.

A functional test, through the container and `isGranted()`, runs the rules the container compiled: see
[compiled rules](/concepts/compiled-rules/).
