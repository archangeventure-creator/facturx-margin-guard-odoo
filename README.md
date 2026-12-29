<p align="center">
  <img src="docs/images/banner.png" alt="Factur-X Margin Guard for Odoo 18, 19 and 20" width="100%">
</p>

<h1 align="center">Factur-X Margin Guard — Odoo 18.0 / 19.0 / 20.0</h1>

<p align="center">
  <strong>Catch supplier price increases on Odoo vendor bills, line by line, before you pay — without Purchase Orders.</strong><br>
  <em>Détectez automatiquement les hausses de prix fournisseurs sur vos factures d'achat Odoo (Factur-X / ZUGFeRD 2.x / XRechnung), sans module Achats.</em>
</p>

<p align="center">
  <a href="https://apps.odoo.com/apps/modules/19.0/facturx_margin_guard"><strong>Get on Odoo Apps Store (€149 · OPL-1)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://apps.odoo.com/apps/modules/18.0/facturx_margin_guard">Odoo 18.0</a>
  &nbsp;·&nbsp;
  <a href="https://apps.odoo.com/apps/modules/19.0/facturx_margin_guard">Odoo 19.0</a>
  &nbsp;·&nbsp;
  <a href="https://apps.odoo.com/apps/modules/20.0/facturx_margin_guard">Odoo 20.0</a>
  &nbsp;·&nbsp;
  <a href="https://filocis.fr/pa-express/?tab=validator"><strong>Free 100% Local Factur-X EN 16931 Validator</strong></a>
</p>

---

> **Official documentation & showcase repository.**  
> The commercial module (`OPL-1`, one-time license €149) is distributed exclusively via the official **[Odoo Apps Store](https://apps.odoo.com/apps/modules/19.0/facturx_margin_guard)** for **Odoo 18.0, 19.0 and 20.0** (Community & Enterprise · Odoo.sh & On-Premise · *not installable on Odoo Online*).

---

## Why SMEs & Odoo Integrators Use Factur-X Margin Guard

Wholesale, food service, construction, manufacturing and retail SMEs frequently post vendor bills directly in Odoo Accounting (`account`) — via OCR or Factur-X / ZUGFeRD PDFs — **without creating Purchase Orders (`purchase`)**. Without a PO, Odoo's standard 3-way matching has no baseline, so silent +5% to +12% supplier hikes erode gross margins for months.

### Core Capabilities
- **Zero `purchase` dependency:** depends only on `account` and `mail`. Compares each line against the latest earlier *posted* vendor bill from the same supplier.
- **4-decimal net unit precision `(16, 4)`:** spots hikes like `€0.0410 -> €0.0440 (+7.32%)` that 2-decimal rounding hides, after line discounts.
- **Real numbers — zero made-up extrapolation:** extra cost on this bill, rolling 12-month impact from actual historical volume bought from that supplier, and gross margin shift in points against `lst_price` (flagging selling-at-loss risk).
- **Native EN 16931 CII XML reader:** parses embedded Factur-X, ZUGFeRD 2.x and XRechnung XML inside PDFs or `.xml` attachments (`BT-1`..`BT-157`, including `BT-149` prices per 100/1,000 units), normalizes 12 UN/ECE Rec. 20 UoMs, and converts multi-currency bills (USD, CHF, GBP → EUR) at bill date.
- **100% local & savepoint-safe:** runs exclusively inside your Odoo DB (`self.env.cr.savepoint()`). Zero external API, zero SaaS subscription, no invoice ever leaves your server.

---

## Product Walkthrough

### 1. Price Alerts Dashboard (`Invoicing > Vendors > Price Alerts`)
![Price Alerts Dashboard](docs/images/screenshot_1_alerts_list.png)

### 2. Vendor Bill Banner, Price Watch Tab & Chatter Alert (Before Payment)
![Vendor Bill Chatter Alert](docs/images/screenshot_2_bill_chatter.png)

### 3. Per-Company Threshold & 40 EN 16931 Accounting / Security Edge Cases
![Settings and 40 EN 16931 Cases](docs/images/screenshot_3_settings_40_cases.png)

---

## Transparent Scope & 40 EN 16931 Edge Cases Verified (`36 PASS + 4 Documented Limits`)

- **Not a PDP / Plateforme Agréée / Peppol Access Point / Schematron validator:** this module inspects vendor bills already inside your Odoo database.
- **Hardened XML security:** `lxml` with `resolve_entities=False`, `no_network=True`, `load_dtd=False`, blocking XXE/DOCTYPE, `NaN`/`Infinity`, impossible dates, and enforcing 10 MB XML / 20 MB PDF anti-DoS caps.
- **4 explicitly documented v1.0.0 boundaries:**
  1. Document-level footer discounts (`BG-20`) are not prorated across product lines.
  2. Corrective invoices (`TypeCode 384`) are parsed like standard vendor bills (`380`).
  3. Prepayment invoices (`TypeCode 386`) are not filtered at XML level.
  4. Unmapped UN/ECE unit codes (e.g. `XBX`) are never guessed — they are flagged under *Lines not compared* in the chatter.

---

## Companion Free Tool — PA-Express & Local Factur-X Validator (France 2026–2027)

Need to check an EN 16931 CII Factur-X / ZUGFeRD PDF or XML **without uploading confidential invoices to any remote server**, or compare French Plateformes Agréées (PA)?

👉 **[https://filocis.fr/pa-express/](https://filocis.fr/pa-express/)** — **100% browser client-side** (`Content-Security-Policy: connect-src 'none'`, zero upload, 12 EN 16931 technical checks, free & no signup).

---

## Version française (Résumé)

**Factur-X Margin Guard** surveille automatiquement vos factures fournisseurs Odoo (`18.0`, `19.0`, `20.0`) et alerte dès qu'un fournisseur augmente son prix unitaire net HT (précision 4 décimales `(16, 4)`, prix aux 100/1 000 unités `BT-149`, multi-devises, 12 unités UN/ECE), **sans dépendance au module Achats (`purchase`)**, sans abonnement et 100 % local.

- **Commander sur l'Odoo Apps Store (`149 €` OPL-1) :** [https://apps.odoo.com/apps/modules/19.0/facturx_margin_guard](https://apps.odoo.com/apps/modules/19.0/facturx_margin_guard)
- **Validateur Factur-X gratuit 100 % local :** [https://filocis.fr/pa-express/](https://filocis.fr/pa-express/)
- **Support & partenaires intégrateurs Odoo :** `support@archangeventure.com` · [https://archangeventure.com](https://archangeventure.com)
