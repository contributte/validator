![](https://heatbadger.now.sh/github/readme/contributte/validator/)

<p align=center>
  <a href="https://github.com/contributte/validator/actions"><img src="https://badgen.net/github/checks/contributte/validator/master?cache=300"></a>
  <a href="https://coveralls.io/r/contributte/validator"><img src="https://badgen.net/coveralls/c/github/contributte/validator?cache=300"></a>
  <a href="https://packagist.org/packages/contributte/validator"><img src="https://badgen.net/packagist/dm/contributte/validator"></a>
  <a href="https://packagist.org/packages/contributte/validator"><img src="https://badgen.net/packagist/v/contributte/validator"></a>
</p>
<p align=center>
  <a href="https://packagist.org/packages/contributte/validator"><img src="https://badgen.net/packagist/php/contributte/validator"></a>
  <a href="https://github.com/contributte/validator"><img src="https://badgen.net/github/license/contributte/validator"></a>
  <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
  <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
  <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Nette integration for [Symfony Validator](https://symfony.com/doc/current/validation.html) with sensible defaults, DI registration, mapping configuration and autowired custom constraint validators.

## Versions

| State       | Version      | Branch   | Nette  | PHP      |
|-------------|--------------|----------|--------|----------|
| stable      | `^2.0`       | `master` | `3.0+` | `>= 8.2` |
| development | `dev-master` | `master` | `3.0+` | `>= 8.2` |

## Installation

To install latest version of `contributte/validator` use [Composer](https://getcomposer.org).

```bash
composer require contributte/validator
```

Register extension:

```neon
extensions:
	validator: Contributte\Validator\DI\ValidatorExtension
```

## Configuration

The extension tries to provide sane defaults so that in most common cases, it works out-of-the-box without the need for further configuration:

- attribute mapping is enabled by default;
- validation errors are translated if `symfony/translation` is installed and configured (see [contributte/translation](https://github.com/contributte/translation));
- mapping cache is stored in `%tempDir%/cache/Symfony.Validator` by default.

If you're not satisfied with these defaults, you can add or override some of the options:

```neon
validator:
	# configure various mapping loaders
	mapping:
		xml: [/path/to/mapping.xml, /path/to/another/mapping.xml]
		yaml: [/path/to/mapping.yml, /path/to/another/mapping.yml]
		methods: [loadValidatorMetadataMethodName]

	# use a different mapping cache implementation
	cache: Symfony\Component\Cache\Adapter\RedisAdapter(@redis.client)

	# configure translator and/or translation domain...
	translation:
		translator: My\Translator
		domain: validator

	# ...or disable translation entirely
	translation:
		translator: false
```

## Usage

This extension exposes a configured implementation of `Symfony\Component\Validator\Validator\ValidatorInterface` in the dependency injection container:

```php
use Symfony\Component\Validator\Validator\ValidatorInterface;

final class MyServiceThatNeedsToValidateStuff
{
	private ValidatorInterface $validator;

	public function __construct(ValidatorInterface $validator)
	{
		$this->validator = $validator;
	}
}
```

### Custom Constraint Validators

If you implement custom constraints and constraint validators, this extension makes sure that all dependencies of the validator constructor are autowired and everything just works:

```php
class VatNumber extends \Symfony\Component\Validator\Constraint {}

class VatNumberValidator extends \Symfony\Component\Validator\ConstraintValidator
{
	public function __construct(
		private ViesService $vies, // <-- this dependency is automatically autowired
	) {
	}

	public function validate($value, \Symfony\Component\Validator\Constraint $constraint)
	{
		if (!$this->vies->validate($value)) {
			$this->context->buildViolation('Value "{{ value }}" is not a valid EU VAT number.')
				->setParameter('{{ value }}', $value)
				->addViolation();
		}
	}
}
```

## Development

See [how to contribute](https://contributte.org/contributing.html) to this package. This package is currently maintained by these authors.

<a href="https://github.com/jiripudil">
    <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/1042159?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
