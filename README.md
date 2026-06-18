# Rent vs Buy Calculator

A small, honest, dependency-free **rent-vs-buy calculator** for washers, dryers, or any rentable equipment. Drop it into any page, configure it for your business, and theme it with CSS variables. No frameworks, no build step, no tracking.

**[Live demo →](https://nashvilleappliancerental.com/guides/rent-vs-buy-washer-dryer-calculator)**

> Built and maintained by [Nashville Appliance Rental](https://nashvilleappliancerental.com), a flat-rate washer and dryer rental service in Nashville, TN. We built this to answer a question every renter asks, so we open-sourced it for anyone running a rental business.

<!-- Add a screenshot here: ![Calculator screenshot](./screenshot.png) -->

## Why this exists

Most rent-vs-buy tools are dishonest by omission. They compare your rental cost against a sticker price and ignore the real cost of owning: the cash due upfront, install, and repairs over time. This one accounts for all of it, and it shows where the break-even actually lands, so the result is something a customer can trust instead of a sales gimmick.

- **Honest math.** Factors in upfront cost, install, and ongoing repairs, not just the purchase price.
- **Live break-even.** The duration slider doubles as a timeline; the crossover point moves as the inputs change.
- **Zero dependencies.** One small JS file. Works in any HTML page or framework.
- **Themeable.** Every color and font is a CSS variable. Match your brand in minutes.
- **Accessible.** Keyboard focus states and reduced-motion support built in.

## Quick start

### Option A: plain HTML

```html
<div id="calculator"></div>
<script type="module">
  import { mountRentVsBuy } from "./src/rent-vs-buy-calculator.js";

  mountRentVsBuy("#calculator", {
    businessName: "Your Rental Co",
    monthlyRate: 79,
    ctaText: "Get a set delivered",
    ctaUrl: "https://example.com/contact",
  });
</script>
```

### Option B: any bundler / framework

```js
import { mountRentVsBuy } from "rent-vs-buy-calculator";
mountRentVsBuy(document.getElementById("calculator"), { monthlyRate: 79 });
```

## Configuration

| Option           | Default       | What it does                                          |
| ---------------- | ------------- | ----------------------------------------------------- |
| `businessName`   | `""`          | Shows "Renting from {name}" on the rent card          |
| `monthlyRate`    | `79`          | Your flat, all-inclusive monthly rental rate          |
| `defaultMonths`  | `12`          | Where the slider starts                                |
| `minMonths`      | `3`           | Slider minimum                                         |
| `maxMonths`      | `60`          | Slider maximum                                         |
| `buyPrice`       | `1400`        | Price to buy a comparable new set                     |
| `installCost`    | `200`         | One-time install cost if buying                       |
| `repairsPerYear` | `100`         | Expected ownership repair cost per year               |
| `currency`       | `"$"`         | Currency symbol                                        |
| `ctaText`        | `"Get started"` | Button label                                         |
| `ctaUrl`         | `"#"`         | Button link                                            |
| `showResaleNote` | `true`        | Shows the honest note about resale value when buying  |

## Theming

Override any of these CSS variables on `.rvb-calc` (or your `:root`):

```css
.rvb-calc {
  --rvb-brand: #2c6e87;       /* primary accent */
  --rvb-warm: #e69a2e;        /* highlight + CTA */
  --rvb-clay: #c2553f;        /* upfront-cost emphasis */
  --rvb-ink: #1d2a33;         /* text */
  --rvb-paper: #fbfaf6;       /* background */
  --rvb-display: "Your Display Font", system-ui, sans-serif;
  --rvb-body: system-ui, sans-serif;
}
```

## How the math works

Renting cost over the period:

```
rentTotal = monthlyRate × months
```

Buying cost over the period:

```
buyTotal = buyPrice + installCost + (repairsPerYear × months / 12)
```

Break-even, the month where the two costs meet:

```
breakEvenMonths = (buyPrice + installCost) / (monthlyRate − repairsPerYear / 12)
```

If the monthly rate is lower than the prorated repair cost, renting wins at every duration.

## License

MIT. See [LICENSE](./LICENSE). Use it, fork it, ship it.

If it helps your business, a link back to [Nashville Appliance Rental](https://nashvilleappliancerental.com) is appreciated but not required.
