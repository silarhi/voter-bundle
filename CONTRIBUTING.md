# Contributing

Contributions are welcome! Bug reports and feature requests go to the
[issue tracker](https://github.com/silarhi/voter-bundle/issues), changes to a pull request against `main`.

## Setup

```bash
composer install
pnpm install # Git hooks: lint-staged formats the staged files on commit
```

## Quality checks

The CI runs PHPUnit on every supported PHP version, with the lowest and the latest dependencies, and PHPStan, PHP CS
Fixer and the `composer.json` checks once. It does not run Rector: run it locally before opening a pull request.

```bash
# Tests
vendor/bin/phpunit

# Static analysis (level: max)
vendor/bin/phpstan analyse

# Code style (drop --dry-run --diff to fix)
vendor/bin/php-cs-fixer fix --dry-run --diff

# Code modernization (drop --dry-run to apply)
vendor/bin/rector process --dry-run

# composer.json
composer validate --strict
composer normalize --dry-run
```

## Documentation

The site, [voter-bundle.silarhi.dev](https://voter-bundle.silarhi.dev), is built from [`docs/`](docs) with
[@silarhi/docs-kit](https://github.com/silarhi/docs-kit): document a change there, in the same pull request, not in the
README.

```bash
cd docs
pnpm install
pnpm dev # http://localhost:4321
```

`pnpm build` checks every internal link. Pull requests touching `docs/` build the site; it is published once merged
into `main`.

## License

By contributing, you agree that your contributions are released under the [MIT License](LICENSE).
