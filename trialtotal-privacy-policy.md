# TrialTotal Privacy Policy

**Effective date: August 11, 2026**

TrialTotal is designed to process data locally in your browser. It has no server, account system, analytics, advertising, tracking, billing, telemetry, or network requests.

## Data accessed

TrialTotal does not read page content in the background. Only after you click **Analyze current page**, it uses Chrome's `activeTab` and `scripting` capabilities to read from that one active tab:

- the page title; and
- a bounded set of visible text nodes beneath likely price, plan, and structured-offer elements.

This content is used immediately to identify possible trial duration, introductory price, recurring price, currency, and billing interval. It is processed locally and is not transmitted anywhere. TrialTotal does not continuously monitor pages and has no host permissions or content scripts.

## Data stored

If you create a reminder, TrialTotal stores the following in Chrome's extension-isolated local storage:

- the service name shown in the page title or edited by you;
- parsed or edited offer fields (currency, durations, prices, interval, start date, and confidence); evidence excerpts are removed before storage;
- the calculated first full-price recurring charge date;
- reminder lead time and timezone; and
- a random reminder/alarm identifier.

TrialTotal does **not** store the analyzed page URL, general browsing history, full page contents, account credentials, payment information, or the downloaded `.ics` file. Creating an `.ics` export constructs and downloads the file locally through browser APIs; TrialTotal does not upload it.

## Data sharing and remote code

TrialTotal does not sell, share, transmit, or disclose data to the developer or third parties because it makes no network requests. It executes only code packaged with the extension. It does not download or execute remote JavaScript, WebAssembly, modules, or other remote code, and does not use `eval` or the `Function` constructor.

## Reminders and deletion

A browser reminder uses Chrome's local alarms and notifications APIs. The popup reloads stored reminder records, including stale records whose alarm may already have fired. Remove an individual reminder from the popup to delete its stored record and alarm, or use **Clear all local reminders and data** to delete all TrialTotal local storage and alarms. A previously downloaded `.ics` file or an event imported into another calendar is outside TrialTotal's storage and must be deleted from your downloads or calendar separately.

Browser reminders are best-effort. If Chrome or your device is closed, off, asleep, or suspended, a reminder may be delayed until the browser runs again.

## Accuracy disclaimer

TrialTotal's parser and calculations are estimates. They may omit or misread taxes, VAT, fees, add-ons, bundles, usage charges, discounts, plan changes, currency conversions, renewal changes, or cancellation/refund conditions. Always verify all terms and deadlines with the subscription provider. TrialTotal does not provide billing, tax, legal, or financial advice.

## Changes and contact

If this policy changes, the effective date and repository copy will be updated. For privacy questions, open an issue in the project's source repository or use the support contact supplied on its Chrome Web Store listing.
