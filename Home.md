# MargiQ — Product Profit & Margin Calculator

> **Know your cost. Own your margin.**
>
> A focused Android calculator for understanding product costs, tax, supplier benefits, and profitability.

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![License](https://img.shields.io/badge/License-See%20Repository-lightgrey)

---

## Welcome to MargiQ

**MargiQ** helps retailers, pharmacists, resellers, and small-business owners understand the economics behind a product before deciding how to price it.

Enter the purchase price, applicable purchase tax, selling price, sales tax, pack size, and supplier benefits. MargiQ calculates effective cost and profitability using tax-aware financial calculations.

MargiQ is designed to be a **profit and margin calculator—not a point-of-sale (POS) system**. It does not aim to replace billing, accounting, inventory, or tax-filing software.

> **Tagline:** Know your cost. Own your margin.  
> **Created by:** SuBZeRo

## Contents

- [Highlights](#highlights)
- [How the calculator works](#how-the-calculator-works)
- [Supplier offers and discounts](#supplier-offers-and-discounts)
- [Understanding the results](#understanding-the-results)
- [Tax and calculation assumptions](#tax-and-calculation-assumptions)
- [Example calculation](#example-calculation)
- [Using the app](#using-the-app)
- [Privacy and local data](#privacy-and-local-data)
- [Technology](#technology)
- [Build from source](#build-from-source)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Limitations](#limitations)
- [Disclaimer](#disclaimer)
- [Repository and support](#repository-and-support)

---

## Highlights

| Capability | What it does |
|---|---|
| **Profit and margin** | Calculates profit, profit margin, markup, and cost percentage. |
| **Purchase tax modes** | Supports tax-inclusive and tax-exclusive purchase prices. |
| **Selling tax modes** | Supports tax-inclusive and tax-exclusive selling prices. |
| **GST and ITC settings** | Models recoverable and non-recoverable purchase GST according to the selected calculation settings. |
| **Units per pack** | Converts pack economics into an estimated cost, revenue, and profit per individual unit. |
| **Supplier discount** | Models a supplier discount applied to the purchase value before purchase GST, when enabled. |
| **Buy X, Get Y Free** | Models free packs received under a supplier offer and spreads the relevant purchase cost across the paid and free packs. |
| **Financial breakdown** | Separates purchase cost, tax, sales revenue, and profitability for easier review. |
| **Cash flow vs. business profit** | Helps distinguish supplier/customer cash totals from the profit calculation. |
| **Calculation history** | Saves calculations for later review. |
| **Share and copy** | Makes it easier to share or copy calculation results. |
| **Theme options** | Supports light, dark, and system theme preferences. |
| **Indian currency formatting** | Presents currency values in Indian Rupees (₹) by default. |

> Feature availability can vary by app version. Consult the release notes and current source code for the exact behavior in a particular build.

## How the calculator works

### 1. Enter product details

- **Product name:** An optional label to identify the calculation.
- **Units per pack:** The number of individual items in one pack, such as 10 tablets per strip or 12 pieces per box.
- **Supplier discount:** Enable this only when a discount applies to the purchase.
- **Supplier offer:** Enable this for an offer such as Buy 10, Get 2 Free.

### 2. Enter purchase details

Provide the purchase price (PTR) per pack, purchase tax mode, purchase GST rate, and the applicable GST/ITC classification.

### 3. Enter selling details

Provide the selling price or MRP per pack, the selling-price tax mode, and the sales GST rate.

### 4. Review the results

Review the headline profit and margin, per-pack and per-unit economics, detailed financial breakdown, and cash-flow comparison.

---

## Supplier offers and discounts

### Supplier discount

A supplier discount reduces the eligible purchase value **before purchase GST is calculated** in the app's specified calculation model.

For example, with a gross taxable purchase value of ₹1,000 and a supplier discount of 10%:

| Item | Amount |
|---|---:|
| Gross purchase value | ₹1,000.00 |
| Supplier discount (10%) | −₹100.00 |
| Net taxable purchase value | ₹900.00 |
| Purchase GST at 5% | ₹45.00 |
| Supplier invoice total | ₹945.00 |

The figures above assume a tax-exclusive purchase price and a discount applied to the full paid-goods value. Tax-inclusive purchase prices require extracting the tax component according to the selected tax mode.

### Buy X, Get Y Free

A free-goods offer increases the number of packs received without increasing the purchase consideration for those free packs, under the calculator's configured assumption.

For an offer of **Buy 10, Get 2 Free**:

- Paid packs: 10
- Free packs: 2
- Total packs received: 12

The effective cost per received pack is calculated by allocating the eligible purchase cost across the 12 packs rather than only the 10 paid packs.

For offers that apply to complete cycles, the free quantity is:

`Free packs = floor(Paid packs ÷ Buy quantity) × Free quantity per offer`

For example, buying 20 packs under Buy 10, Get 2 Free earns 4 free packs. An incomplete offer cycle does not earn another free allocation unless the supplier's actual offer terms say otherwise.

### Combining the benefits

When both supplier benefits are enabled, the calculator should apply the discount to the paid-goods purchase value first, calculate purchase GST according to the selected tax mode and configured assumptions, and then allocate the eligible economic purchase cost across the paid and free packs.

Supplier benefits should be disabled independently when their respective toggles are off.

---

## Understanding the results

### Profit

Profit is the difference between net sales revenue and the economic purchase cost used by the selected calculation settings.

`Profit = Net sales revenue − Economic purchase cost`

The exact total depends on the active purchase quantity and supplier-benefit settings represented by the calculation.

### Profit margin

Profit margin measures profit as a percentage of net sales revenue.

`Profit margin (%) = Profit ÷ Net sales revenue × 100`

Margin uses sales revenue as the denominator.

### Markup

Markup measures profit relative to economic purchase cost.

`Markup (%) = Profit ÷ Economic purchase cost × 100`

Markup uses cost as the denominator. It is not the same as profit margin.

### Cost percentage

Cost percentage expresses economic purchase cost as a percentage of net sales revenue.

`Cost percentage (%) = Economic purchase cost ÷ Net sales revenue × 100`

Where the denominator is zero, the relevant percentage may be undefined and should not be interpreted as a meaningful margin.

### Per-pack and per-unit economics

The app uses **Units per Pack** to express equivalent unit economics:

`Per-unit value = Corresponding per-pack value ÷ Units per pack`

Displayed per-unit figures may be rounded for readability. Totals should be calculated from full-precision values rather than multiplying rounded display figures.

---

## Tax and calculation assumptions

MargiQ provides configurable tax-aware calculations. The result depends on the values and classifications selected by the user.

- **Tax-exclusive purchase price:** Purchase GST is calculated in addition to the entered purchase price, subject to the supplier-discount model.
- **Tax-inclusive purchase price:** The included purchase tax is extracted from the entered amount using the selected GST rate.
- **Recoverable GST / ITC:** Eligible recoverable purchase tax is treated separately from economic purchase cost according to the selected settings.
- **Non-recoverable purchase GST:** Non-recoverable tax contributes to economic cost.
- **Tax-exclusive selling price:** Output GST is added to the entered selling price.
- **Tax-inclusive selling price:** The included output tax is separated from the customer-facing price.
- **Supplier discounts:** Under the documented app model, the discount reduces paid-goods taxable value before purchase GST is calculated.
- **Free goods:** Under the documented app model, free packs add no purchase consideration and no additional purchase GST is charged on those free packs. Real-world treatment can depend on the supplier's invoice and applicable tax rules.

Always check the actual supplier invoice and the tax treatment applicable to your business. The app's calculation assumptions are not a determination of legal tax treatment.

## Example calculation

This illustrative example shows why supplier offers can materially affect unit economics.

**Assumptions**

- PTR: ₹100 per paid pack, tax-exclusive
- Purchase GST: 5%
- Offer: Buy 1, Get 1 Free
- Supplier discount: 0%
- Units per pack: 10
- Selling price: ₹150 per pack, tax-inclusive
- Sales GST: 5%
- Purchase GST is fully recoverable for the business-profit calculation

**Purchase side**

| Item | Amount |
|---|---:|
| Paid pack value | ₹100.00 |
| Purchase GST (5%) | ₹5.00 |
| Supplier invoice total | ₹105.00 |
| Free packs received | 1 |
| Total packs received | 2 |
| Cash outlay allocated per received pack | ₹52.50 |
| Economic purchase cost per received pack, excluding recoverable GST | ₹50.00 |

**Selling side**

For a ₹150 tax-inclusive selling price at 5% GST:

- Net sales revenue per pack: approximately ₹142.86
- Output GST per pack: approximately ₹7.14
- Economic purchase cost per received pack: ₹50.00
- Illustrative business profit per pack: approximately ₹92.86

These values are illustrative and assume the offer and tax settings above. Actual supplier documentation and tax treatment may differ.

---

## Using the app

1. Open MargiQ.
2. Enter a product name if you want to identify the calculation in history.
3. Enter the number of individual units in one pack.
4. Enable and configure the supplier discount if applicable.
5. Enable and configure a Buy X, Get Y Free offer if applicable.
6. Enter the purchase price, purchase tax mode, GST rate, and GST/ITC classification.
7. Enter the selling price, selling tax mode, and sales GST rate.
8. Review the headline results and detailed financial breakdown.
9. Save the calculation if you want to revisit it later.
10. Use the available share or copy actions to share the result.

### Tips for reliable results

- Double-check whether the supplier price is tax-inclusive or tax-exclusive.
- Use the GST rate that applies to the product and invoice.
- Confirm whether purchase GST is actually eligible for input tax credit.
- Enter the supplier discount according to the supplier's terms.
- Check whether the offer applies per complete cycle or under another supplier-specific rule.
- Compare the computed invoice total with the actual supplier invoice.

---

## Privacy and local data

MargiQ uses local Android storage components for application preferences and calculation history in the current architecture. Review the app's actual permissions, source code, and privacy documentation for the specific build you install.

Do not enter confidential customer information or other sensitive data unless the app's handling of that data has been reviewed and is appropriate for your needs.

A package/application ID change can cause Android to treat a build as a separate app. If moving between builds with different application IDs, export or otherwise preserve important history before removing the old installation.

## Technology

The project is built with native Android technologies:

| Component | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Design system | Material 3 |
| Architecture | MVVM-style presentation and state management |
| Local persistence | Room |
| Preferences | DataStore |
| Financial arithmetic | `BigDecimal`-based calculations |
| Build system | Gradle Wrapper |
| Tests | JVM unit tests, with Android tests where configured |

The repository's source code and Gradle configuration are the authoritative references for exact dependency versions and implementation details.

## Build from source

### Requirements

- A compatible JDK configured for the repository's Gradle version
- Android SDK and the SDK platforms/build tools required by the project
- Git
- Windows PowerShell or a compatible terminal

### Clone the repository

```bash
git clone https://github.com/Dr-SuBZeRo/MargiQ.git
cd MargiQ
```

### Run unit tests

On Windows PowerShell:

```powershell
.\gradlew.bat test
```

### Run lint

```powershell
.\gradlew.bat lintDebug
```

### Build a debug APK

```powershell
.\gradlew.bat assembleDebug
```

The APK is normally generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Use the Gradle Wrapper (`gradlew` / `gradlew.bat`) rather than relying on a separately installed Gradle version.

> Build success depends on the current source, installed Android SDK components, compatible JDK, and dependency availability. Run the commands locally and inspect the results rather than assuming a build has passed.

## Testing

The project includes tests for financial calculations and ViewModel behavior. Depending on the checked-out revision, migration and Android UI tests may also be present.

When changing financial formulas, add regression tests for:

- Tax-inclusive and tax-exclusive purchase prices
- Tax-inclusive and tax-exclusive selling prices
- Recoverable and non-recoverable GST
- Zero, negative, and boundary input values
- Supplier discount and free-goods combinations
- Full-precision calculations and currency rounding
- Database migration and historical-record preservation
- Independent feature toggles and their disabled states

Never weaken a financial assertion solely to make a test pass.

## Roadmap

Potential areas for continued development include:

- Continued refinement of the compact Product Details experience
- Independent supplier-discount and free-goods toggles
- Additional regression tests for combined supplier benefits
- Improved accessibility and small-screen usability
- Continued database migration and release-build verification
- More complete user-facing documentation

Roadmap items are plans, not a guarantee that they are implemented in the current release.

## Limitations

- MargiQ is a calculator, not a POS, billing, inventory ledger, or accounting platform.
- Per-unit figures are derived from pack-level economics using Units per Pack.
- The calculator's free-goods and GST assumptions may not match every supplier invoice or tax situation.
- Calculated margins depend on correct input values and tax classifications.
- A calculated profit is an estimate under the selected assumptions, not a guarantee of realized profit.
- The app should not be treated as a substitute for professional accounting or tax advice.

## Disclaimer

MargiQ is provided as a product-profitability aid. Users are responsible for confirming product prices, discounts, tax rates, input tax credit eligibility, supplier-offer terms, and applicable legal requirements. Verify important decisions against source invoices and advice from a qualified professional.

## Repository and support

- **Source code:** [Dr-SuBZeRo/MargiQ](https://github.com/Dr-SuBZeRo/MargiQ)
- **Issues and bug reports:** [Open an issue](https://github.com/Dr-SuBZeRo/MargiQ/issues)
- **Maintainer / creator:** SuBZeRo

When reporting a bug, include the app version, Android version, relevant input values, expected result, actual result, and steps to reproduce. Do not include private customer or other sensitive data.
