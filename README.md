![Missing Translations](docs/images/banner.svg)

# experius/module-missingtranslations

Magento 2 module **`Experius_MissingTranslations`** (`registration.php`) that scans the codebase for translatable strings, generates CSV files of missing translations, imports translations into Magento’s database (`translation` table), and provides an admin UI to view and edit them.

## Business value / Commercial overview

### Problem and audience

Multilingual Magento shops often ship with **untranslated UI text** after upgrades, new extensions, or custom development. Finding those gaps usually means developer time (CLI, CSV files, language packs) and separate workflows for **merchants** who want to fix wording in the admin without editing code.

This module bridges that gap for:

| Audience | How they benefit |
|----------|------------------|
| **Shop owners / merchants** (B2C or B2B, single or multi–store view) | Manage storefront wording via **database translations** in the admin instead of only via deployment files. |
| **Content / marketing / admin users** | Search, filter, and edit **Original String** / **Translated String** pairs; use **Translate Missing String** for phrases that still need a translation. |
| **Developers / agencies** | Generate **missing-translation CSVs** for agencies or language packs; automate nightly imports with **cron**; run **CLI** on pipelines or after releases. |

End **customers** do not use this module directly; they only see results on the **storefront** when Magento applies database and file-based translations (standard Magento behavior).

### Example scenarios (from supported flows)

1. **Post-upgrade gap analysis:** A developer runs `experius_missingtranslations:collect --magento --locale nl_NL`, shares the CSV with a translator, then imports completed strings via CLI or edits them in the admin grid.
2. **Merchant self-service:** Missing and existing phrases are imported into the database (CLI or cron). A merchant filters the grid by **Has a translation** = No and fills in **Translated String** inline or via **Edit**.
3. **Ongoing maintenance:** Cron jobs (when enabled) insert **newly found** existing CSV and missing CSV entries each night on **global** scope for every locale used by a store view—reducing manual re-import after new modules go live.
4. **Store-view-specific copy:** The same locale on different store views can use `--store` on CLI or choose **Store** on forms when translations must differ (the module supports per–store-id rows in `translation`).

### Where it is visible

| Surface | Visibility |
|---------|------------|
| **Storefront** | No dedicated pages or blocks from this module. Translations take effect through Magento’s normal translation layer (database `translation` table + language packs). |
| **Admin** | **Stores → Translations → Database / Inline** (grid and forms); **Stores → Settings → Configuration → General → General → Locale Options** (three extra fields). |
| **CLI** | Three `bin/magento` commands (collection and database import). |
| **Filesystem** | Optional CSV output under `app/i18n/{vendor}/missing/` or `var/i18n/{vendor}/missing/`. |

### Related Experius dependency

Composer requires **`experius/module-formselectchosen`** (`1.0.*`). The **Translate Missing String** form uses Chosen-based selects (`Experius_FormSelectChosen` templates/components). Install that package with this module.

### Limitations (what this module does **not** do)

- **No REST/SOAP web API** in this package (`webapi.xml` is absent); PHP service contracts are for internal use only.
- **No admin or storefront UI** outside translation management (no new customer checkout, CMS, or theme features).
- **No automatic overwrite** of existing database translations on import—only phrases **not already** in the DB for that store/locale are inserted (`TranslationCollector::updateTranslationDatabase`).
- **No `--force` sync** from CSV when a DB row already exists (not implemented in code).
- **Strings longer than 255 characters** are skipped on database insert (Magento `translation` table limitation, documented in `TranslationCollector`).
- **Missing-translation DB import** reads **CSV files** produced by collect (or placed in the missing folder), not a full live codebase scan at import time.
- **Cron** imports only on **global** scope (`store_id = 0`); cron enable flags are **default scope only**.
- **JavaScript translations** may require a **static content deploy** before they appear on the storefront (`notice.phtml`); the module does not manage `js-translation.json` updates (removed in release 4.0.0 per `CHANGELOG.md`).
- **Path filters** during collection exclude many core areas (e.g. admin, cron, several `magento/module-*` paths)—see `Helper\Data::$filters`.
- **Theme stack:** No Hyvä-, Luma-, or theme-specific code in this repository; compatibility is via standard Magento translation mechanisms only.

---

## Description (technical summary)

- **Collect missing translations** from a directory or the full Magento root (`--magento`), writing CSV files (original phrase, empty translation).
- **Import** existing (from parsed CSV/language data) and missing (from missing CSV) strings into the **`translation`** table for admin editing.
- **Admin grid** with inline edit, edit/delete actions, **Translate Missing String**, and **Custom New Translation (Advanced)** (via controllers/layouts).
- Adds column **`different`** on `translation` to flag whether translated text differs from the original (**Has a translation** in the grid).

---

## Requirements and compatibility

| Requirement | Source |
|-------------|--------|
| **PHP** | `^7.4 \|\| ^8.0 \|\| ^8.1` (`composer.json`) |
| **Composer package** | `experius/module-formselectchosen` `1.0.*` |
| **Magento module (sequence)** | `Magento_Translation` (`etc/module.xml`) |

**Magento edition/version** is not constrained in this package’s `composer.json`. The project’s Magento install must include `Magento_Translation` and satisfy the PHP constraint.

**Hyvä / Luma / themes:** Not referenced in code. Storefront behavior depends on Magento core translation loading for your theme.

**Module name / package:**

| | |
|--|--|
| Composer | `experius/module-missingtranslations` |
| Magento module | `Experius_MissingTranslations` |

---

## Installation

```bash
composer require experius/module-missingtranslations
bin/magento module:enable Experius_MissingTranslations
bin/magento setup:upgrade
bin/magento cache:flush
```

Run `bin/magento setup:di:compile` and static content deployment when your deployment process requires them.

---

## Configuration

**Admin path:** **Stores → Settings → Configuration → General → General → Locale Options**

| Config path | Label | Admin scopes (`system.xml`) | Default (`etc/config.xml`) |
|-------------|-------|-----------------------------|----------------------------|
| `general/locale/language_vendor` | Language vendor for missing translations | Default, Website, Store | `experius` |
| `general/locale/cron_existing_translations` | Existing translations cron enabled | Default only | Not defined; cron runs only when set to **Yes** |
| `general/locale/cron_missing_translations` | Missing translations cron enabled | Default only | Not defined; cron runs only when set to **Yes** |

**Admin field comments:**

- *Existing translations cron enabled:* “If enabled all newly found existing translations are inserted into the database every night”
- *Missing translations cron enabled:* “If enabled all newly found missing translations are inserted into the database every night”

**Missing translation CSV directory** (`Helper\Data::getTranslationDirectory`):

1. `{magento_root}/app/i18n/{language_vendor}/missing/{locale}.csv`
2. If `app` is not writable: `{magento_root}/var/i18n/{language_vendor}/missing/{locale}.csv`

Example with defaults: `app/i18n/experius/missing/nl_NL.csv`.

---

## Features and usage

### Recommended workflow

1. Generate missing-translation CSVs per locale (CLI).
2. Import existing and/or missing strings into the database (CLI or cron).
3. Edit in **Stores → Translations → Database / Inline**.
4. Optionally enable cron so new strings are imported nightly (global scope, all store-configured locales).

### Missing translations → CSV

```bash
php bin/magento experius_missingtranslations:collect [-m|--magento] [-l|--locale="..."] [-s|--store="..."] [directory]
```

Example:

```bash
php bin/magento experius_missingtranslations:collect --magento --locale nl_NL
```

| Input | Behavior |
|-------|----------|
| `--magento` / `-m` | Scan from Magento base path (`BP`). Do not pass `directory`. |
| `directory` | Required without `--magento`. |
| `--locale` / `-l` | Required (e.g. `nl_NL`). |
| `--store` / `-s` | Optional store ID for frontend emulation during collection. |

Collection uses parsers for **PHP, HTML, JS, and XML** (`Module\I18n\ServiceLocator`). Phrases without a translation for the locale are written to the output CSV.

**Usage ideas:**

1. **Translation agency:** Complete the CSV externally; optionally repackage as a language pack (`language.xml`, `registration.php`).
2. **File layout for missing phrases:** `app/i18n/{Vendor}/missing/{locale}.csv` (vendor from **Language vendor for missing translations**).
3. **Database:** Import via CLI or cron below.

### Database translations (existing and missing)

Imports only keys **not already** in the database for the given `store_id` and `locale`. Sets `different` to `0` when translate equals original, else `1`.

```bash
php bin/magento experius_missingtranslations:existing-translations-to-database --global --locale nl_NL
php bin/magento experius_missingtranslations:missing-translations-to-database --global --locale nl_NL
```

| Option | Description |
|--------|-------------|
| `--locale` / `-l` | Required |
| `--global` / `-g` | `store_id = 0`; do not use with `--store` |
| `--store` / `-s` | Required when `--global` is omitted |

**Existing** import: loads translations via the module’s i18n parser (`collectTranslations`). **Missing** import: reads phrases from the missing CSV file for that locale (`collectMissingTranslations`).

### Admin: Database / Inline

- **Menu:** **Stores → Translations → Database / Inline** (`Experius::experius_translation` under `Experius::translations`)
- **Page title:** “Database Translations” (`Translation\Index`)
- **Notice block:** `Experius_MissingTranslations::notice.phtml` — JS-related translations may need a deploy before they apply on the storefront.
- **Grid UI component:** `experius_translation_index` — columns: ID, Original String, Translated String (inline editor → `translation/inlineEdit`), Locale, **Has a translation** (`different`), Store, Actions (Edit / Delete).
- **Toolbar button:** **Translate Missing String** → `translation/translate` (form `experius_translation_form_translate`).
- **Add Translation (advanced):** `translation/new` — form `experius_translation_form_new`, fieldset **Custom New Translation (Advanced)**.
- **Edit:** `translation/edit` — form `experius_translation_form`, fieldset **Update Translation** (locale/store/string locked on edit via disable-on-option components).

Saving a **new** translation removes that string from the missing CSV when applicable (`Helper\Data::removeFromFile`). Inline edit and save recalculate `different`.

**Translate Missing String — phrase source:**

- Changing **Locale** triggers AJAX `POST …/experius_missingtranslations/ajax/phrases` (`Controller\Adminhtml\Ajax\Phrases`), which returns database rows for that locale where `translate` is empty, null, or equals `string`.
- The **Original String** select also supports options from the missing CSV (empty translation column) via `TranslatableString` + **Experius FormSelectChosen**; the form notice states strings may need to be generated via cron/CLI first.

---

## Technical reference

### Admin routes and controllers

**Router:** `admin` → front name `experius_missingtranslations` (`etc/adminhtml/routes.xml`)

| Controller | ACL resource | Purpose |
|------------|--------------|---------|
| `Translation\Index` | `…::Translation_view` | Grid |
| `Translation\Edit` | `…::Translation_update` | Edit form |
| `Translation\NewAction` | `…::Translation_save` | New (advanced) form |
| `Translation\Translate` | `…::Translation_view` | Translate missing form |
| `Translation\Save` | `…::Translation_save` | Save POST |
| `Translation\Delete` | `…::Translation_delete` | Delete |
| `Translation\InlineEdit` | `…::Translation_update` | Grid inline save |
| `Ajax\Phrases` | `…::Translation_view` | JSON phrase list for translate form |

Base abstract controller default ACL: `Experius_MissingTranslations::Translation`.

### Admin layouts (`view/adminhtml/layout`)

| Layout handle | UI component / template |
|---------------|-------------------------|
| `experius_missingtranslations_translation_index` | `notice.phtml` + `experius_translation_index` |
| `experius_missingtranslations_translation_edit` | `experius_translation_form` |
| `experius_missingtranslations_translation_new` | `experius_translation_form_new` |
| `experius_missingtranslations_translation_translate` | `experius_translation_form_translate` |

### Admin templates and JavaScript

| Asset | Role |
|-------|------|
| `view/adminhtml/templates/notice.phtml` | JS translation / deploy notice on grid |
| `view/adminhtml/web/js/components/locale.js` | Locale select on translate form; triggers phrase reload |
| `view/adminhtml/web/js/action/locale.js` | AJAX load of phrases into Chosen select |

There is **no** `view/frontend` directory in this module.

### Admin blocks (form buttons)

`Block\Adminhtml\Translation\Edit\` — `BackButton`, `DeleteButton`, `SaveButton`, `SaveAndContinueButton`, `GenericButton`.

### ACL resources (`etc/acl.xml`)

| Resource ID | Title |
|-------------|-------|
| `Experius_MissingTranslations::Translation` | Translation (parent) |
| `Experius_MissingTranslations::Translation_save` | Save Translation |
| `Experius_MissingTranslations::Translation_delete` | Delete Translation |
| `Experius_MissingTranslations::Translation_update` | Update Translation |
| `Experius_MissingTranslations::Translation_view` | View Translation |

**Menu** entries use Magento resource `Magento_Backend::content` (`etc/adminhtml/menu.xml`), not the Experius ACL IDs above.

### CLI commands (`etc/di.xml` → `CommandList`)

| Command | Class | Description (from command) |
|---------|-------|----------------------------|
| `experius_missingtranslations:collect` | `CollectMissingTranslationsCommand` | Collect all missing translations by the language code |
| `experius_missingtranslations:existing-translations-to-database` | `ExistingTranslationsToDatabase` | Add all existing csv translations to database for easy editing |
| `experius_missingtranslations:missing-translations-to-database` | `MissingTranslationsToDatabase` | Add all missing translations to database for easy editing |

All three set area code `frontend` before processing.

### Cron (`etc/crontab.xml`, group `default`)

| Job name | Schedule | Callback | Enabled when |
|----------|----------|----------|--------------|
| `experius_missingtranslations_add_existing_to_database` | `13 3 * * *` | `Cron\Collect::existingTranslations` | `general/locale/cron_existing_translations` = Yes |
| `experius_missingtranslations_add_missing_to_database` | `23 3 * * *` | `Cron\Collect::missingTranslations` | `general/locale/cron_missing_translations` = Yes |

For each enabled job: `store_id = 0`, locales = distinct `general/locale/code` values from all store views (`Model\Config\Source\Locale`).

### Events and plugins

- **`etc/events.xml`:** not present — **no observers** declared in this module.
- **Plugins:** none in `etc/di.xml`.

### Dependency injection preferences and virtual types

**Preferences:**

- `Api\TranslationRepositoryInterface` → `Model\TranslationRepository`
- `Api\Data\TranslationInterface` → `Model\Translation`

**Virtual type:** `Experius\MissingTranslations\Model\ResourceModel\Translation\Grid\Collection` — grid data source on table `translation`, resource model `Magento\Translation\Model\ResourceModel\Translate`.

**Grid data source name:** `experius_translation_grid_data_source`.

### Database

**Table:** Magento core **`translation`** (primary key `key_id` per `Model\ResourceModel\Translation`).

**Schema change** (`etc/db_schema.xml`):

| Column | Type | Comment |
|--------|------|---------|
| `different` | `smallint`, nullable | Whether translated text differs from original |

**Row fields written on import/save** (from `TranslationCollector` / controllers) include: `string`, `translate`, `store_id`, `locale`, `crc_string`, `different`.

No new tables; no `Setup/` patches or data patches in the module.

### Web API

| | |
|--|--|
| `etc/webapi.xml` | **Absent** — no REST/SOAP endpoints |
| Service contracts | `Api\TranslationRepositoryInterface`, `Api\Data\TranslationInterface`, `Api\Data\TranslationSearchResultsInterface` (internal/admin use) |

### Module translations (`i18n/`)

| File | Purpose |
|------|---------|
| `i18n/en_US.csv` | English phrases for admin UI labels (grid, config-related strings, etc.) |
| `i18n/nl_NL.csv` | Dutch translations for the same module strings |

Examples of translatable module strings: “Database Translations”, “Translate Missing String”, “Has a translation”, cron field labels.

---

## Uninstall

```bash
bin/magento module:disable Experius_MissingTranslations
composer remove experius/module-missingtranslations
bin/magento setup:upgrade
bin/magento cache:flush
```

Removing the module does not drop the `different` column from `translation`. Drop it manually if required.

---

## Changelog

Release history: [CHANGELOG.md](CHANGELOG.md).