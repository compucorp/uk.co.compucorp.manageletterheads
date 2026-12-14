[![Tests](https://github.com/compucorp/uk.co.compucorp.manageletterheads/actions/workflows/unit-test.yml/badge.svg)](https://github.com/compucorp/uk.co.compucorp.manageletterheads/actions/workflows/unit-test.yml)

# ManageLetterheads

## What is ManageLetterheads Extension?
This extension adds functionality for creating multiple letterhead designs so that these can be selected by other users when creating emails and PDF letters.

## How do I get ManageLetterheads?

### Technical Requirements
* CiviCRM 5.45 or later. The automated tests run on CiviCRM 6.4.1 with PHP 8.3.

### Installation
If this is the first time you use a CiviCRM extension, please see the [CiviCRM extensions documentation](https://docs.civicrm.org/sysadmin/en/latest/customize/extensions/) for full instructions on how to install and configure extensions.

You can get the latest release of ManageLetterheads from [Github repository release page](https://github.com/compucorp/uk.co.compucorp.manageletterheads/releases).

Contact info@compucorp.co.uk if you need any assistance with installation.

## Running the tests
Both test suites run against an installed CiviCRM site with the extension enabled, and use `cv` to find it. Run them from the extension directory.

The JavaScript (Karma/Jasmine) suite is under `tests/js`. It needs Node from `.nvmrc` and Chrome (set `CHROME_BIN` if Chrome is not on the default path):

```bash
npm ci
npm test
```

The PHPUnit 9 suite is under `tests/phpunit`. It installs into a separate test database, which `civicrm.settings.php` names in `$GLOBALS['_CV']['TEST_DB_DSN']`:

```bash
phpunit9
```

The GitHub Actions workflow in `.github/workflows/unit-test.yml` builds such a site (CiviCRM 6.4.1 on `compucorp/php-fpm.civicrm:8.3`, MySQL 8.0) and runs both suites on every pull request.

## Support
Please contact the following email if you have any question: <hello@compucorp.co.uk>

Paid support for this extension is available, please contact us either via Github or at <hello@compucorp.co.uk>
