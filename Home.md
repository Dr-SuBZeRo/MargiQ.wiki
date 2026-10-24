<div align="center">

<img src="https://raw.githubusercontent.com/Dr-SuBZeRo/MargiQ/main/Icon/icon.png" alt="MargiQ app icon" width="120" />

# MargiQ

### Know your cost. Own your margin.

**A focused Android calculator for product profitability, pricing decisions, supplier discounts, and buy-more-get-free offers.**

<p>
  <a href="https://github.com/Dr-SuBZeRo/MargiQ"><img src="https://img.shields.io/badge/Platform-Android-0F9D58?style=flat-square&logo=android&logoColor=white" alt="Android" /></a>
  <a href="https://github.com/Dr-SuBZeRo/MargiQ"><img src="https://img.shields.io/badge/Built%20with-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" /></a>
  <a href="https://github.com/Dr-SuBZeRo/MargiQ"><img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" /></a>
  <a href="https://github.com/Dr-SuBZeRo/MargiQ"><img src="https://img.shields.io/badge/Currency-INR%20₹-C9A227?style=flat-square" alt="Indian Rupee" /></a>
</p>

[Repository](https://github.com/Dr-SuBZeRo/MargiQ) · [Report a Bug](https://github.com/Dr-SuBZeRo/MargiQ/issues) · [Request a Feature](https://github.com/Dr-SuBZeRo/MargiQ/issues)

</div>

---

## ✦ Overview

MargiQ helps you understand the economics behind a product before you decide how to price it. Enter your purchase price, applicable GST settings, selling price, pack size, and supplier benefits to see how they affect cost, profit, margin, and markup.

Designed with a clean, premium interface, MargiQ focuses on **clear financial answers without the complexity of a point-of-sale system**.

> **The principle:** know the true cost of what you receive, understand the tax treatment, and make pricing decisions with confidence.

## At a glance

| Capability | What it helps you do |
|---|---|
| Product profitability | Estimate profit per pack and per individual unit |
| GST-aware calculations | Work with tax-inclusive or tax-exclusive prices |
| Input Tax Credit settings | Distinguish recoverable GST from non-recoverable tax |
| Supplier discount | Apply a percentage discount before purchase GST |
| Buy X, Get Y Free | Spread paid-goods cost across paid and free packs |
| Margin and markup | Understand profit relative to sales revenue and cost |
| Financial breakdown | Inspect purchase value, tax, revenue, and profit components |
| Cash flow vs. business profit | See why invoice cash outlay can differ from economic cost |
| Calculation history | Save and revisit previous calculations |
| Share and copy | Share or copy calculation results |
| Appearance settings | Choose light, dark, or system theme |

*Features depend on the version installed. Consult the current repository and release notes for the exact functionality available in a given build.*

---

## ✧ How MargiQ works

<ol>
  <li><strong>Describe the product.</strong> Enter a product name and the number of individual units contained in one pack.</li>
  <li><strong>Enter purchase details.</strong> Add the purchase price, purchase GST rate, tax mode, and the applicable GST/ITC classification.</li>
  <li><strong>Add supplier benefits.</strong> If applicable, enable a supplier discount and/or a Buy X, Get Y Free offer.</li>
  <li><strong>Enter selling details.</strong> Set the intended selling price, sales GST rate, and tax mode.</li>
  <li><strong>Review the result.</strong> Compare effective cost, profit, margin, markup, and the detailed financial breakdown.</li>
  <li><strong>Save when useful.</strong> Store a calculation for later reference or share its results.</li>
</ol>

## Financial concepts

### Profit

Profit is calculated from net sales revenue after sales tax is accounted for, minus the economic purchase cost under the selected purchase-tax and Input Tax Credit settings.

**Conceptual formula**

`Profit = Net sales revenue − Economic purchase cost`

The exact calculation basis depends on whether the entered prices include GST and whether purchase GST is recoverable.

### Profit margin

Margin describes profit as a percentage of net sales revenue.

`Profit margin (%) = Profit ÷ Net sales revenue × 100`

Margin answers: **“What percentage of the sales revenue is profit?”**

### Markup

Markup describes profit as a percentage of economic cost.

`Markup (%) = Profit ÷ Economic purchase cost × 100`

Markup answers: **“How much profit is earned relative to the cost?”**

> **Margin and markup are not interchangeable.** A product can have a 25% margin and a different markup percentage because they use different denominators.

### Cost per individual unit

When a pack contains multiple tablets, capsules, pieces, or other units, MargiQ can derive an equivalent per-unit cost and profitability from the pack-level calculation.

`Per-unit value = Corresponding pack value ÷ Units per pack`

Displayed values may be rounded for currency presentation. Totals should be calculated using full-precision intermediate values rather than multiplying rounded display values.

---

## Supplier benefits

### Supplier discount

A supplier discount reduces the purchase value before purchase GST is calculated in MargiQ's specified calculation model.

**Illustrative example**

| Item | Amount |
|---|---:|
| Gross taxable purchase value | ₹1,000.00 |
| Supplier discount (10%) | −₹100.00 |
| Net taxable purchase value | ₹900.00 |
| Purchase GST (5% of ₹900) | ₹45.00 |
| Supplier invoice total | ₹945.00 |

This example assumes a tax-exclusive price and that the stated GST rate applies to the discounted taxable value.

### Buy X, Get Y Free

A supplier may provide extra packs at no additional purchase consideration. The cost of paid goods is then allocated across the paid and free packs received.

**Illustrative example: Buy 1, Get 1 Free**

| Item | Amount |
|---|---:|
| Price per paid pack before GST | ₹100.00 |
| Paid packs | 1 |
| Free packs | 1 |
| Total packs received | 2 |
| Purchase GST at 5%, charged on paid consideration under the app's assumption | ₹5.00 |
| Supplier invoice total | ₹105.00 |
| Cash outlay per pack received, including GST | ₹52.50 |
| Economic cost per pack received if the ₹5 GST is fully recoverable | ₹50.00 |

The difference between cash outlay and economic cost is important. Recoverable GST can affect cash paid to the supplier without being an economic expense when the buyer is entitled to claim the credit.

### Combining discount and free goods

When both benefits are enabled, the discount reduces the paid-goods taxable value first. The offer then determines how many additional packs are received for no additional purchase consideration. The effective cost is allocated across all packs received.

Always verify that the calculation matches the supplier's actual invoice and offer terms.

---

## Understanding the financial breakdown

MargiQ's detailed breakdown is intended to make the result explainable, not just display a single profit number.

Depending on the active version and inputs, review the relevant lines for:

- Gross purchase value and supplier discount
- Net taxable purchase value
- Purchase GST and invoice cash outlay
- Free-goods benefit and total packs received for cost allocation
- Economic purchase cost after applicable GST/ITC treatment
- Selling price and sales GST
- Net sales revenue
- Effective cost and profit per pack
- Equivalent per-unit economics
- Profit margin, markup, and cost percentage
- Cash flow compared with business profit

If a line does not apply to the current inputs, its value may be zero or the line may be omitted.

## GST and calculation assumptions

MargiQ is a calculation aid. Tax treatment can depend on the jurisdiction, the supplier's invoice, the nature of a discount or free supply, and the user's eligibility for Input Tax Credit.

- Tax-inclusive prices contain the applicable tax within the entered price.
- Tax-exclusive prices have tax added to the entered price.
- Recoverable purchase GST may be excluded from economic cost when the configured ITC assumptions apply.
- Non-recoverable purchase tax is included in economic cost under the app's calculation model.
- Supplier discounts are modeled before purchase GST.
- The Buy X, Get Y Free calculation assumes free packs add no purchase consideration and purchase GST is calculated on discounted paid-goods consideration only.
- Actual invoicing and GST treatment may differ. Confirm special cases with a qualified tax professional.

**Do not use a calculator output as a substitute for checking the supplier's invoice or applicable tax rules.**

---

## Product scope

MargiQ is a **product margin calculator**, not a point-of-sale application or inventory-management system.

The calculator is designed to estimate pack-level profitability and equivalent per-unit economics. Unless a future version explicitly adds these capabilities, it does not track individual sales transactions, customer accounts, invoices, stock movements, or loose-unit sales from opened packs.

For example, calculating the equivalent profit per tablet does not by itself record the sale of three individual tablets from a ten-tablet strip.

---

## Privacy and data

Review the app's current source code and privacy documentation before relying on any particular data-handling statement.

The project uses local Android storage components such as Room and DataStore in its architecture. The precise information stored, any optional sharing behavior, and backup or transfer support should be confirmed against the version you install.

When changing package IDs or moving between app installations, do not assume that Android will automatically transfer the old installation's private database. Export or back up important history before uninstalling an existing version.

---

## Technology

The project is built with Android development technologies, including:

- **Kotlin** — application language
- **Jetpack Compose** — declarative UI
- **Material 3** — UI components and design system
- **Room** — local structured data persistence
- **DataStore** — application preferences
- **ViewModel / MVVM-style separation** — UI state and application logic
- **Gradle** — build automation

The exact dependency versions and SDK requirements are maintained in the repository's Gradle configuration.

## Install and build

### Install a release

Use only an APK published by the project owner through a trusted release channel. Do not treat an arbitrary debug APK as a production release.

See the [MargiQ repository](https://github.com/Dr-SuBZeRo/MargiQ) for current release and download information.

### Build from source

Requirements:
- Android Studio or a compatible Android development environment
- A compatible JDK
- Android SDK components required by the project's Gradle configuration

On Windows, from the repository root:

```powershell
.\gradlew.bat test
.\gradlew.bat lintDebug
.\gradlew.bat assembleDebug
```

The standard debug APK output is normally located at:

```text
app\build\outputs\apk\debug\app-debug.apk
```

Use the JDK version and SDK configuration specified by the current project. If a command fails, inspect the Gradle output and test report rather than assuming the build succeeded.

## Versioning and compatibility

Application identity, version name, version code, Room schema, and migrations can change between releases. Check the current Gradle files and release notes for the installed version.

A change to the Android application ID can cause Android to treat the build as a separate app. Existing private app data may not transfer automatically. Back up important calculations before switching to a build with a different application ID.

## Troubleshooting

<details>
  <summary><strong>My profit differs from the supplier's invoice total</strong></summary>

  Cash paid and economic purchase cost are not necessarily the same. If purchase GST is recoverable under the selected ITC settings, the tax can be part of the invoice cash outlay without being part of economic cost. Compare the purchase-tax mode, tax rate, classification, discount, and offer assumptions.
</details>

<details>
  <summary><strong>My margin and markup percentages differ</strong></summary>

  This is expected. Margin divides profit by net sales revenue; markup divides profit by economic purchase cost.
</details>

<details>
  <summary><strong>The per-unit figure does not multiply exactly to the pack total</strong></summary>

  Currency display values are rounded. The calculation should use full-precision values internally, so multiplying a displayed rounded per-unit amount may produce a small rounding difference.
</details>

<details>
  <summary><strong>My old history is missing after installing another build</strong></summary>

  Check whether the new build uses a different application ID. Android keeps each app's private data separate by application identity. Do not uninstall the old installation until you have confirmed a supported export or migration path.
</details>

<details>
  <summary><strong>The build fails on my computer</strong></summary>

  Verify the JDK version, Android SDK installation, Gradle wrapper, available memory, and the exact failing task. Start with one Gradle command at a time and use the project's wrapper.
</details>

---

## Contributing and feedback

Ideas, bug reports, and improvements are welcome.

1. Search existing [issues](https://github.com/Dr-SuBZeRo/MargiQ/issues) before opening a new one.
2. Include the app version and Android version when reporting a bug.
3. For calculation issues, provide a reproducible example with purchase price, tax mode, tax rate, discount, offer, selling price, and expected result.
4. Never include private customer, supplier, or business information in a public issue.

- [Open an issue or feature request](https://github.com/Dr-SuBZeRo/MargiQ/issues)
- [Browse the source code](https://github.com/Dr-SuBZeRo/MargiQ)

## Credits

<div align="center">

**MargiQ**  
*Know your cost. Own your margin.*

Created by **SuBZeRo**

[GitHub Repository](https://github.com/Dr-SuBZeRo/MargiQ)

</div>
