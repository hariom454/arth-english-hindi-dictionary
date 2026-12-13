# Privacy Policy — Arth: English Hindi Dictionary

**Last Updated:** December 13, 2026

## Overview
Arth is committed to protecting your privacy. This policy explains exactly what data the extension handles and how.

## What Data Is Transmitted

When you double-click a word, **only that single word** (or, for an inflected form such as "books", its base word) is sent to up to three external services to power the core feature:

- **Wiktionary** (`en.wiktionary.org`, Wikimedia Foundation) — retrieves curated Hindi translations. Words are requested in lower case and as typed.
- **Dictionary API** (`api.dictionaryapi.dev`) — retrieves English phonetics and pronunciation audio
- **MyMemory Translation API** (`api.mymemory.translated.net`) — used only as a fallback when Wiktionary has no Hindi translation

Explicit/offensive English words are, by default, **not looked up at all**.

No page content, URLs, browsing history, or any other information is transmitted. These services have their own privacy policies and, like any web service, can see your IP address. We do not store or log the words sent to these services — we have no backend.

## What Is Stored Locally

Words you choose to **Save** are stored in your browser's local storage using Firefox's `browser.storage.local` API. This data:
- Never leaves your device
- Is never sent to any server
- Can be deleted at any time from the extension's settings panel (individually or all at once)
- Is permanently deleted when you uninstall the extension

To make repeat lookups fast and reduce load on the free services, the extension also keeps a **lookup cache** (the meanings of up to 300 recently looked-up words, kept for 7 days) in the same local storage. It never leaves your device, is cleared when the extension updates, and is deleted on uninstall.

## What We Do NOT Collect

- Personal information (name, email, location)
- Browsing history or visited URLs
- Website content beyond the word you selected
- Analytics or usage statistics
- Device information or identifiers

## Third-Party Services

The extension makes HTTPS requests to:

| Service | Purpose | Their Privacy Policy |
|---|---|---|
| en.wiktionary.org | Curated Hindi translations (CC BY-SA 4.0) | https://foundation.wikimedia.org/wiki/Policy:Privacy_policy |
| api.dictionaryapi.dev | English phonetics + audio | https://dictionaryapi.dev |
| api.mymemory.translated.net | Fallback Hindi translation | https://mymemory.translated.net/blog/api-privacy-policy/ |

## Your Controls

- **Disable extension globally** — toggle in the settings panel stops all processing
- **Disable on a specific site** — per-site toggle in the settings panel
- **Offensive words** — hidden by default; a setting controls whether their meanings are shown
- **Delete saved words** — delete individually or clear all from the settings panel
- **Uninstall** — removes all locally stored data permanently

## Children's Privacy

This extension does not knowingly collect data from children under 13.

## Changes to This Policy

If this policy changes, the "Last Updated" date above will be updated. Significant changes will be noted in the extension's changelog.

## Contact

For privacy questions, please open an issue at https://github.com/hariom454/arth-english-hindi-dictionary/issues.
