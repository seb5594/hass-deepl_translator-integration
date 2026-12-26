# Changelog

## 2026.12.26

- Handle both asyncio and built-in timeouts on older Python versions in the REST client and OAuth/MCP transport, while preserving cancellation and existing connection-error behavior.

## 2026.11.20

- Publish the first build of the day without a build suffix. Later builds use .1, .2, and so on.

## 2026.11.17.1

- Suggest the setup under *Devices & services* after installation and a restart. This uses the
  mDNS advertisement of the Home Assistant instance itself, so nothing outside the local network
  is contacted. Configured and ignored accounts are not suggested again.
- Configure one API-key account in `configuration.yaml` (`api_key`, `default_target_language`,
  `update_interval`, `cache_size`, `discover_translator`; `!secret` works). The account is
  imported into a normal config entry, an existing account with the same key is adopted, and
  rotating the key in YAML updates the same account instead of adding a second one.
- An existing YAML account is updated before it is set up, so changed values apply at the first
  start without an additional reload.

## 2026.11.14.1

- **Security:** `deepl_translator.translate_document` and `deepl_translator.translate_structure`
  read and write files in the configuration folder, so only administrators may call them now.
  Before, any logged-in user could read files such as `.storage/auth` through
  `translate_structure`, send any text file to DeepL, or overwrite configuration files with
  `output_file` and `overwrite`. Automations and scripts are not affected.

## 2026.11.07.1

- Use the exact version for release tags and titles, without a leading `v`.
- Sort manifest keys as required by Hassfest.

- Prepare a release validated by the shared HASS Marketplace workflow, including HACS and Hassfest without ignored checks.
- Keep the generated Marketplace submission files available as a workflow artifact.

## 2026.11.06.1

- Expose `deepl_translator.get_usage` for account-specific character usage and remaining quota, with optional refresh and explicit unavailable/unlimited responses. OAuth reports that usage is unsupported.
- Support the usage preview in Custom Integration Translator 2026.11.06.1 without sharing internal coordinator objects.

## 1.0.0b4

- Also discover Custom Integration Translator 2026.11.05.4+ on Core 2023.7 and newer.

- Add a per-account switch to disable Custom Integration Translator discovery. Remove pending confirmation cards when no other loaded account enables discovery; preserve manual setup and account-selection forms.

## 1.0.0b3

- Discover an installed Custom Integration Translator (2026.11.05.3 or newer) on Home Assistant 2026.11+ after startup or HACS/Marketplace installation. Offer a native setup card, respect existing and ignored entries, and remove listeners when the account unloads. No polling, automatic downloads or translation requests are added.

## 1.0.0b2

- The integration is now called DeepL Translator, its domain is `deepl_translator` and its services are
  `deepl_translator.*`. The repository was renamed to `hass-deepl_translator-integration`.
- Choose how to sign in: with an API key as before, or by logging in at DeepL (OAuth, experimental). The OAuth
  account translates text and structured data through DeepL's hosted MCP server; documents, usage sensors and
  placeholder protection need an API key.
- Requests are checked before anything is sent: quota, target and source language, formality, text sizes and file
  types. If a request cannot be translated completely, it fails with a clear message and nothing is sent or billed.
- Original icon and logo (a house with two speech bubbles) in `brand/`, with dark variants.
- Published under the MIT license.
- Shared checks, brand rendering and test helpers moved to the workflow engine.

## 1.0.0b1

- First beta of DeepL Translator for Home Assistant 2023.7 and newer, for free (`:fx`) and Pro API keys.
- Services `translate_text`, `translate_document`, `translate_structure` and `get_languages`, all of
  which return their result to the caller.
- `translate_structure` translates only the text values of JSON and YAML files or inline data and puts them back
  into the original layout (indentation, key order, quoting, comments); it can select keys, skip technical values,
  shield placeholders and do a `dry_run`.
- Usage sensors for characters used, limit, remaining, percent used and the end of the billing period.
- Default target language preselected from the server language; options for the usage refresh interval and the
  translation cache.
- Reauthentication when DeepL rejects the stored key, diagnostics without the API key, English and German
  translations.
