# Changelog

All notable changes to `laravel-screenshot` will be documented in this file.

## 1.2.1 - 2026-12-26

### What's changed

* Require version 5.6 or higher of `spatie/browsershot`, which contains security fixes. Browsershot stays optional when you use another driver.
* Write the Browsershot options to a file by default. If you published the config file, set `write_options_to_file` to `true` yourself.
* Support selectors that contain quotes in `waitForSelector()`

If Composer keeps an older version of this package, update both packages:

```bash
composer require spatie/browsershot:^5.6 -W
composer update spatie/laravel-screenshot
```
**Full Changelog**: https://github.com/spatie/laravel-screenshot/compare/1.2.0...1.2.1

## 1.1.2 - 2026-12-26

### What's changed

* Require version 5.6 or higher of `spatie/browsershot`, which contains security fixes. Browsershot stays optional when you use another driver.
* Write the Browsershot options to a file by default. If you published the config file, set `write_options_to_file` to `true` yourself.
* Support selectors that contain quotes in `waitForSelector()`
* Add support for Laravel 13

If Composer keeps an older version of this package, update both packages:

```bash
composer require spatie/browsershot:^5.6 -W
composer update spatie/laravel-screenshot
```
**Full Changelog**: https://github.com/spatie/laravel-screenshot/compare/1.1.1...1.1.2

## 1.1.1 - 2026-02-22

### What's Changed

- Lower PHP requirement to ^8.3

## 1.1.0 - 2026-02-20

Add WaitUntil enum for type-safe wait-until options

## 0.0.1 - 2026-02-12

### What's Changed

* Bump dependabot/fetch-metadata from 2.4.0 to 2.5.0 by @dependabot\[bot\] in https://github.com/spatie/laravel-screenshot/pull/2
* Bump aglipanci/laravel-pint-action from 2.5 to 2.6 by @dependabot\[bot\] in https://github.com/spatie/laravel-screenshot/pull/4
* Bump stefanzweifel/git-auto-commit-action from 5 to 7 by @dependabot\[bot\] in https://github.com/spatie/laravel-screenshot/pull/3
* Bump actions/checkout from 4 to 6 by @dependabot\[bot\] in https://github.com/spatie/laravel-screenshot/pull/1

### New Contributors

* @dependabot\[bot\] made their first contribution in https://github.com/spatie/laravel-screenshot/pull/2

**Full Changelog**: https://github.com/spatie/laravel-screenshot/commits/0.0.1

## 1.0.0 - 2026-02-12

- initial release
