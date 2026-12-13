# Legacy Bonds — Design System

Reviewed from *Choose Website Colors.pdf* (December 2026). Use this file for colour, type and component decisions on the Legacy Bonds site.

> Other files in `design/` (e.g. `design.md`, `navbar-mzansi-design.md`) were written for older template sites such as "Mzansi Bonds". They do **not** apply to Legacy Bonds.

---

## 1. Review of the proposed palette

**Verdict: adopt it, with four accessibility fixes.**

The proposal suits the brief. It extends the logo's aqua and charcoal with a deep navy for credibility and a light champagne accent for "legacy". The roles are clearly defined and the colour distribution (40% white, 20% navy) keeps the site calm and trustworthy.

Contrast was checked against WCAG 2.1 AA (4.5:1 for body text, 3:1 for large text of 24px+, or 19px+ bold).

| Pairing | Ratio | Result |
|---|---|---|
| Navy `#183449` on white | 12.9 | ✅ Excellent: headings, nav, footer |
| Charcoal `#515151` on white | 7.9 | ✅ Body copy |
| Charcoal on Soft Aqua / Light Grey | 7.2 / 7.3 | ✅ |
| Champagne `#D6BB91` on navy | 7.0 | ✅ Accent text on navy |
| Navy text on Aqua | 5.4 | ✅ Use for aqua buttons |
| Emerald `#278568` on white | 4.5 | ✅ Just passes |
| **White on Aqua `#00B8D4`** | **2.4** | ❌ Fails, even for large text |
| **Aqua text on white** (links) | **2.4** | ❌ Fails |
| **Slate `#71808C` on white** | **4.1** | ❌ Fails for small text |
| Slate on Light Grey / Soft Aqua | 3.7 | ❌ |
| **Champagne on white** | **1.9** | ❌ Decorative only |

### The four fixes

1. **Aqua buttons use navy text, not white.** The PDF mock-up already does this ("Apply Now"). If a white-text button is wanted, use **Aqua Deep `#007E94`** (white on it: 4.8 ✅).
2. **Links and small aqua text use Aqua Deep `#007E94`.** Brand Aqua is for fills, icons and decoration. Brand Aqua on white is only 2.3:1, so it fails even for large headings. Aqua accent words in headings use **Aqua Strong `#0099B3`** (3.4:1, passes for large text).
3. **Darken Slate to `#5E6B76`** (5.5 on white, 5.0 on Light Grey ✅). It reads almost the same.
4. **Champagne is never used for text on light backgrounds.** Use it for thin rules, icons and accent text on navy. If champagne-coloured text is needed on white, use **Champagne Deep `#8A6D3B`** (4.9 ✅).

### Other observations

- **Brand aqua.** The logo file's aqua measures **`#00BDDB`**. The PDF says `#00B8D4` and the site currently uses `#1BB8DC`, both close approximations. Standardise on **`#00BDDB`** so the site matches the logo exactly.
- **Charcoal.** The logo grey measures `#545454`, and the footer was set to it at the client's request. The PDF's `#515151` is visually identical. Standardise on **`#545454`**.
- **Champagne and the old site.** Champagne is a softer cousin of the gold used on the Solomon Capital site this was built from. At 5% of the page as an accent it reads as "premium" rather than "Solomon". Keep it rare.
- **evo brand guidelines.** The site must stay within evo Homeloans' guidelines. Navy, champagne and emerald are additions to the evo look, so check them with the evo contact before the site goes live.

---

## 2. Colour tokens

These are the final values to use on the site, after the fixes above.

### Brand
| Token | Hex | Notes |
|---|---|---|
| `aqua` | `#00BDDB` | From the logo. Fills, icons, highlights (not text on white) |
| `aqua-strong` | `#0099B3` | Aqua accent words in large headings |
| `aqua-deep` | `#007E94` | Links, small aqua text, white-text buttons |
| `charcoal` | `#545454` | From the logo. Body copy |
| `white` | `#FFFFFF` | Main background |

### Secondary
| Token | Hex | Notes |
|---|---|---|
| `navy` | `#183449` | Main secondary colour: headings, nav text, footer, feature bands |
| `soft-aqua` | `#E6F7FA` | Calculator blocks, info panels, forms |
| `slate` | `#5E6B76` | Captions, secondary text (darkened from `#71808C`) |
| `light-grey` | `#F3F5F7` | Alternating sections, card backgrounds |
| `champagne` | `#D6BB91` | Premium accent: rules, icons, text on navy only |
| `champagne-deep` | `#8A6D3B` | Champagne-tone text on light backgrounds, if ever needed |
| `emerald` | `#278568` | Approvals, savings, success states only |

### Target distribution
White 40% · Navy 20% · Aqua 15% · Soft Aqua 10% · Light Grey 10% · Champagne 5%

---

## 3. Usage rules

| Element | Colour |
|---|---|
| Page background | White |
| Alternating section background | Light Grey |
| H1 / H2 headings | Navy (an accent phrase may be Aqua, e.g. "done right.") |
| Body copy | Charcoal |
| Captions, helper text | Slate |
| Links | Aqua Deep, underline on hover |
| Primary button | Aqua fill + **navy** text; hover: Aqua Deep fill + white text |
| Secondary button | Transparent, navy border + navy text |
| Navigation links | Navy; active/hover underline in Aqua |
| Footer | Navy background, white text, Champagne small accents (see open decision 1) |
| Feature band (e.g. "About Us") | Navy background, white text, Champagne eyebrow |
| Calculator / info blocks | Soft Aqua background, navy headings |
| Cards | White on Light Grey sections, or Light Grey on white sections |
| Icons | Aqua (Champagne on navy) |
| Success / approval / savings | Emerald |
| WhatsApp float | WhatsApp green `#25D366` (recognised platform colour, exempt) |

**Don'ts**
- No white text on brand Aqua.
- No Champagne text on white, Light Grey or Soft Aqua.
- No Emerald for decoration; it signals "approved".
- No more than one Champagne element per screen.

---

## 4. Typography

| Use | Font | Weights |
|---|---|---|
| Headings, titles | **Montserrat** | 600 SemiBold, 700 Bold |
| Buttons, navigation | **Montserrat** | 500 Medium |
| Body, forms, figures | **Inter** | 400, 500, 600 |

Montserrat matches the logo's wordmark, which the current font (Outfit) does not. Inter is very legible for numbers, which matters on the calculator pages.

**Cost:** two font families instead of one. Load only the weights listed above, with `display=swap`:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Montserrat:wght@500;600;700&display=swap" rel="stylesheet">
```

---

## 5. Current site → new palette

What would change if the palette is applied. Status as of the current build.

| Section | Now | With new palette |
|---|---|---|
| Brand aqua (`$secondary`) | `#1BB8DC` | `#00BDDB` |
| Primary buttons | Darkened aqua gradient, white text | Aqua fill, navy text |
| Headings | Charcoal `#545454` | Navy `#183449` |
| Body text (`$font-color-2`) | `#5B6470` | Charcoal `#545454` |
| Section background (`$paper`) | `#F4F8FA` | Light Grey `#F3F5F7` (near-identical) |
| Menu bar links | Charcoal | Navy |
| Hero | White fade over photo, charcoal + aqua headline | Navy headline + Aqua accent (keep the photo treatment) |
| Process card | White card, aqua step numbers | No change; step numbers in Aqua Deep |
| Documents checklist | White panel, charcoal tabs | Soft Aqua panel; active tab Navy |
| Calculator cards | Dark aqua / mid aqua / charcoal gradients | Navy / Aqua Deep / Soft Aqua (navy text), or all Soft Aqua with navy icons |
| About Us band | Aqua gradient | Navy band, Champagne eyebrow (as in the PDF concept) |
| "Why choose" cards | White + charcoal "What you get" | White + navy "What you get" |
| "Ready to find the right deal?" | Charcoal gradient | Navy |
| "Every step starts somewhere" | Subtle-prism (white → aqua) | No change |
| FAQ | Old navy `#233863` | Navy `#183449`, or Light Grey with white cards |
| Footer | Charcoal `#545454` (client request) | Navy (see open decision 1) |
| Contact page heading / CTA | Old navy `#002d62` | Navy `#183449` |

### SCSS implementation (`_assets/base/_variables.scss`)

```scss
$aqua:            #00BDDB;
$aqua-strong:     #0099B3;
$aqua-deep:       #007E94;
$charcoal:        #545454;
$navy:            #183449;
$soft-aqua:       #E6F7FA;
$slate:           #5E6B76;
$light-grey:      #F3F5F7;
$champagne:       #D6BB91;
$champagne-deep:  #8A6D3B;
$emerald:         #278568;

// Map to the existing variable names used across the SCSS
$secondary:       $aqua;       // CTA / accent colour
$primary:         $navy;       // headings
$brand-grey:      $charcoal;
$font-color-2:    $charcoal;
$paper:           $light-grey;
```

Several older stylesheets still hard-code colours from the previous site (`#233863`, `#002d62`, etc. in `_faq.scss`, `_contact.scss`, `_calculators.scss`). Replace those with the tokens above when applying the palette.

---

## 6. Decisions taken (December 2026)

- **Footer:** navy, with champagne headings.
- **Fonts:** Montserrat for headings, Inter for body text.
- **Hero copy:** the client's line "Your home loan, done right." is kept.
- **Calculator page heroes:** full width, navy to Aqua Deep gradient with an aqua glow and a champagne glow. An aqua-to-champagne line runs along the bottom edge, and the eyebrow is champagne.
- **Home calculator cards:** navy, Aqua Deep, and Soft Aqua with navy text.
- **Layout width:** cards and card rows are 1100px wide on desktop. The contact page uses the same 1100px grid: profile and office hours side by side, then the quick actions and the CTA band.

## 7. Still open

1. **evo approval:** confirm navy, champagne and emerald with evo Homeloans before launch.
