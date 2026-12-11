# experius/module-missingtranslations

Magento 2 module **Experius_MissingTranslations** that scans the codebase for translatable strings, generates CSV files of missing translations, imports translations into Magento’s database (`translation` table), and provides an admin UI to view and edit them.

## Description

This module helps merchants and developers keep storefront translations complete and maintainable:

- **Collect missing translations** from a custom directory or the full Magento installation (`--magento`), and write them to CSV files (original string with an empty translation).
- **Import CSV and missing strings into the database** so translations can be edited in the admin (database / inline translations).
- **Admin grid** at **Stores → Translations → Database / Inline** to filter, inline-edit, add, and translate strings—including a **Translate Missing String** flow backed by phrases from the missing-translation CSV files.
- **Optional nightly cron jobs** (disabled until enabled in config) to import existing CSV translations and missing translations for all locales used by at least one store view.

The module extends Magento’s core `translation` table with a `different` column to indicate whether the translated string differs from the original (useful for filtering “missing” vs translated entries in the grid).

## Requirements

| Requirement | Source |
|-------------|--------|
| **PHP** | `^7.4 \|\| ^8.0 \|\| ^8.1` (`composer.json`) |
| **Composer package** | `experius/module-formselectchosen` `1.0.*` (`composer.json`) |
| **Magento module** | `Magento_Translation` (load order in `etc/module.xml`) |

Magento core version constraints are **not** declared in this package’s `composer.json`; ensure your project’s Magento version includes the Translation module and is compatible with the PHP constraint above.

## Installation

```bash
composer require experius/module-missingtranslations
bin/magento module:enable Experius_MissingTranslations
bin/magento setup:upgrade
bin/magento cache:flush
```

Run `bin/magento setup:di:compile` and static content deployment when your deployment process requires them.

## Configuration

**Admin path:** **Stores → Settings → Configuration → General → General → Locale Options**

| Config path | Label | Scopes | Default (`etc/config.xml`) |
|-------------|-------|--------|----------------------------|
| `general/locale/language_vendor` | Language vendor for missing translations | Default, Website, Store | `experius` |
| `general/locale/cron_existing_translations` | Existing translations cron enabled | Default only | *(not set in `config.xml`; cron runs only when set to **Yes**)* |
| `general/locale/cron_missing_translations` | Missing translations cron enabled | Default only | *(not set in `config.xml`; cron runs only when set to **Yes**)* |

**Field comments (admin):**

- *Existing translations cron enabled:* “If enabled all newly found existing translations are inserted into the database every night”
- *Missing translations cron enabled:* “If enabled all newly found missing translations are inserted into the database every night”

**Missing translation CSV output directory** (from `Experius\MissingTranslations\Helper\Data`):

1. `{/magento_root}/app/i18n/{language_vendor}/missing/{locale}.csv` (created when writable)
2. If `app` is not writable (e.g. some cloud setups), `{/magento_root}/var/i18n/{language_vendor}/missing/{locale}.csv`

`language_vendor` comes from configuration (default `experius`), e.g. `app/i18n/experius/missing/nl_NL.csv`.

## Features and usage

### Recommended workflow

1. Generate missing-translation CSVs per locale (CLI below).
2. Optionally import existing and missing strings into the database (CLI or cron).
3. Edit translations in **Stores → Translations → Database / Inline**.
4. Optionally enable cron jobs so new module strings are imported nightly on **global** scope (`store_id = 0`) for every locale assigned to at least one store view.

### Missing translations → CSV

Generates a CSV with the original phrase and an empty translation.

```bash
php bin/magento experius_missingtranslations:collect [-m|--magento] [-l|--locale="..."] [-s|--store="..."] [directory]
```

Example (full Magento root):

```bash
php bin/magento experius_missingtranslations:collect --magento --locale nl_NL
```

- **`--magento` / `-m`:** Scan from Magento’s base path (`BP`). Do not pass `directory` when this flag is set.
- **`directory`:** Required when `--magento` is not used; path to parse.
- **`--locale` / `-l`:** Required locale code (e.g. `nl_NL`).
- **`--store` / `-s`:** Optional store ID for environment emulation during collection.

**Usage ideas:**

1. **Translation agency:** Send the CSV for translation; after completion, rename/remove the `missing` path segment and package as a language pack (`language.xml`, `registration.php`) if desired.
2. **Admin editing via CSV layout:** For admin flows that read missing phrases from file, use the expected path `app/i18n/{Vendor}/missing/{locale}.csv` (e.g. `app/i18n/experius/missing/nl_NL.csv`).
3. **Database import:** Use the database import commands or cron (below).

### Database translations (existing and missing)

Imports only phrases **not already** present in the database for the given store and locale. Existing CSV imports set `different = 1` when translation ≠ original; missing imports typically have `different = 0` until edited in admin.

**Manual CLI:**

```bash
php bin/magento experius_missingtranslations:existing-translations-to-database --global --locale nl_NL
php bin/magento experius_missingtranslations:missing-translations-to-database --global --locale nl_NL
```

| Option | Description |
|--------|-------------|
| `--locale` / `-l` | Required locale |
| `--global` / `-g` | Use global scope (`store_id = 0`). Do not combine with `--store`. |
| `--store` / `-s` | Store ID when `--global` is not used (required in that case). Per-store import is only needed when the same language differs per store view. |

### Admin: Database / Inline grid

- **Menu:** **Stores → Translations → Database / Inline**
- **ACL:** `Experius_MissingTranslations::Translation` (with save, delete, update, view children in `etc/acl.xml`)
- **Grid columns:** Original String, Translated String (inline editable), Locale, **Has a translation** (`different`), Store
- **Translate Missing String:** Button opens a form to pick a phrase from missing-translation CSV data (via admin AJAX) and save a new translation
- **Note:** JavaScript file translations may not apply until the next deploy (see `view/adminhtml/templates/notice.phtml`): e.g. add-to-cart, minicart text, some error messages.

## CLI commands

| Command | Description |
|---------|-------------|
| `experius_missingtranslations:collect` | Collect missing translations to CSV |
| `experius_missingtranslations:existing-translations-to-database` | Insert new existing CSV translations into `translation` |
| `experius_missingtranslations:missing-translations-to-database` | Insert new missing translations into `translation` |

## Cron jobs

Configured in `etc/crontab.xml` (group `default`). Each job no-ops unless the matching config flag is **Yes**.

| Job name | Schedule | Method | Config flag |
|----------|----------|--------|-------------|
| `experius_missingtranslations_add_existing_to_database` | `13 3 * * *` | `Collect::existingTranslations` | `general/locale/cron_existing_translations` |
| `experius_missingtranslations_add_missing_to_database` | `23 3 * * *` | `Collect::missingTranslations` | `general/locale/cron_missing_translations` |

Cron runs on **global scope** for all locales returned from store locale configuration (`general/locale/code` per store).

## Events, plugins, and preferences

- **Events / observers:** None declared in this module.
- **Plugins:** None declared in `etc/di.xml`.
- **Preferences** (`etc/di.xml`):
  - `Experius\MissingTranslations\Api\TranslationRepositoryInterface` → `Experius\MissingTranslations\Model\TranslationRepository`
  - `Experius\MissingTranslations\Api\Data\TranslationInterface` → `Experius\MissingTranslations\Model\Translation`

## Database

`etc/db_schema.xml` adds one column to Magento’s existing **`translation`** table:

| Column | Type | Comment |
|--------|------|---------|
| `different` | `smallint`, nullable | Marks whether translated text differs from the original string |

No additional tables are defined by this module.

## API endpoints

Service contracts exist (`Api/TranslationRepositoryInterface`, `Api/Data/TranslationInterface`). There is **no** `etc/webapi.xml`; REST/SOAP web APIs are not exposed by this package.

## Uninstall

```bash
bin/magento module:disable Experius_MissingTranslations
composer remove experius/module-missingtranslations
bin/magento setup:upgrade
bin/magento cache:flush
```

Disabling/removing the module does not automatically drop the `different` column from `translation`. Remove it manually if your policy requires a clean schema.

## Changelog

Release history is in [CHANGELOG.md](CHANGELOG.md).