# GeM Purchase Register

An independent, offline-capable browser tool for preparing purchase requirement sheets and organising product alternatives for India's Government e-Marketplace (GeM).

Designed for procurement staff, stores, laboratories and other teams preparing requirements for medicines, reagents, consumables, equipment and general supplies. It helps translate a total requirement into seller-pack quantities and produces a printable reference sheet with product links and QR codes.

**This is not an official GeM application. It does not place orders or connect to a GeM account.**

## Getting started

### Online

Open the repository's GitHub Pages website (the URL is available under the repository's **Settings → Pages** or its About section). No application account or installation is required.

### Offline

1. Open [`index.html`](index.html) in this repository and download the raw file using GitHub's download control.
2. Save it as `index.html` on your computer.
3. Open the saved file in a modern browser with JavaScript enabled.

The register, calculations, QR generation and printing are designed to work without an internet connection. Opening GeM listings requires internet access. Download a fresh copy when the application is updated.

## Features

| Feature | Description |
| --- | --- |
| Required items | Enter each item and its total requirement once. |
| Product alternatives | Maintain up to three alternatives per item in preference order. |
| Packing and quantity | Calculate order quantities from compatible requirement and seller-pack units; manually override when necessary. |
| URL checking | Identify malformed HTTPS links before generating QR codes. |
| QR codes | Generate product-link QR codes locally using the bundled encoder. |
| List management | Add, remove, reorder and reuse items; reorder or clear alternatives; undo the most recent list change when available. |
| Review and checks | Review populated alternatives and inspect incomplete or questionable entries before printing. |
| Ordering view | Select one alternative per item, open its link, copy its quantity and track temporary verification marks. |
| Print / Save PDF | Produce a compact A4 reference sheet, with alternatives separated by OR. |
| Document formatting | Adjust fonts, text sizes, line spacing, margins, orientation, QR size and table borders. |
| JSON backups | Export and import editable registers including comments and formatting. |
| Reuse saved items | Select product references from an earlier JSON register without carrying over old order quantities. |
| Local drafts | Optionally save a draft in the same browser for later restoration. |

## How to use

### 1. Prepare the requirement

Select **+ Add required item**. Enter the item description or specification and the total quantity needed, including the unit where appropriate. Each item has three alternative product slots; you need not fill all three.

### 2. Record product alternatives

For each suitable product, enter its name, exact seller packing and full HTTPS product URL copied from the actual listing. List alternatives in preference order, subject to applicable procurement rules. A valid URL generates a QR code; scan or open it to verify the destination.

### 3. Verify the order quantity

The tool converts compatible units and determines the number of seller packs needed, rounding up where necessary. The number is a proposed order quantity, not an independently verified GeM selling unit.

| Total requirement | Seller packing | Calculated order quantity |
| --- | --- | ---: |
| 2000 ml | 2 × 50 ml | 20 |
| 2 L | 4 × 100 ml | 5 |
| 3 units | 1 unit | 3 |
| 250 ml | 100 ml | 3 (300 ml supplied) |

These examples are illustrative, not product recommendations. Enter compatible units. A plain number is interpreted in the other field's unit; explicit units are preferable. For mixed or unusual packing, use the manual order quantity and verify it yourself. Review excess quantities and warnings before proceeding.

### 4. Check and review

- Use **Check entries** to identify issues that need attention. Resolve warnings and independently verify the product details.
- Use **Review filled entries** to see the populated alternatives without the editing controls.
- Add any necessary purchase-list comments in the comments field.

### 5. Save and print

Select **Save entries (.json)** to download an editable backup. Use **Load entries** to reopen it; loading replaces the current register, so save your current work first.

Select **Print / Save PDF** and choose a printer or the browser's Save as PDF option. The default layout is A4 landscape. Use the formatting gear to adjust the layout if necessary. Only populated alternatives are intended to print, with OR separators; comments appear when entered. Inspect the print preview, page breaks and QR legibility before distributing the document. Disable browser-added headers and footers if they are unwanted.

### 6. Use the ordering view

Open **Ordering view**, select a suitable alternative for each item and verify the live listing, selling unit, stock and order limits. Copy the order quantity if needed and mark the entry checked after verification. This is a temporary checklist; it neither places an order nor changes the printed register.

### 7. Reuse or restore previous work

**Reuse from saved list** allows you to search and select items from a previous JSON backup. Product names, seller packing and URLs are reused; enter new required quantities and review the listing again. The import supports up to 500 required items. Use JSON export as the primary backup method.

## Data and privacy

The supplied application is a standalone HTML/CSS/JavaScript file. Register editing and QR generation take place in the browser; the implementation does not include a backend for submitting purchase records or a GeM account integration.

- Entries are held in the current page during editing. **Keep local draft** optionally stores a copy in browser local storage. Use **Restore draft** or **Delete draft** to manage it. Turning off local saving does not itself delete a previously stored draft.
- Local drafts are not cloud backups and may be lost when browser data is cleared, the browser profile changes, or storage is blocked. Online and offline copies may have separate storage.
- Exported JSON files and printed PDFs can contain internal procurement details. Keep them in approved storage and share only with authorised recipients. Do not commit real purchase records to this public repository or attach them to public issues.
- GitHub Pages hosts the application and may process ordinary website access information under its own privacy policy. Opening product links takes you to external websites governed by their own policies.
- On shared devices, delete local drafts and remove downloaded files when appropriate. No encryption or access control for local drafts or exported JSON is provided by the tool.

## Limitations and responsible use

This tool is a preparation and reference aid, not an official purchase register certification, inventory system, product recommendation engine or procurement approval system. URL validation does not prove a listing is authentic or current. QR codes encode the supplied URL, not a verified product identity. It does not check live prices, stock, eligibility, specifications, seller reliability, delivery conditions or applicable purchase procedures. Independently verify all relevant details on [the official GeM portal](https://gem.gov.in/) and follow your organisation's rules before procurement. Calculations and manual overrides must be checked by the responsible user.

A modern desktop browser is recommended for editing wide tables and printing. Mobile screens may require horizontal scrolling. Font discovery, clipboard operations, local storage and print output depend on browser support and permissions. No comprehensive cross-browser or security certification is claimed.

## Feedback and contributions

Use the **Issues** tab in this repository and select **New issue** to report a bug or request a feature. A GitHub account is required to post. Include the browser, steps to reproduce, expected and actual behaviour, and a fictional example if relevant. Please remove confidential data from screenshots and attachments.

Code contributions are welcome through pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and manual test checklist. See [CHANGELOG.md](CHANGELOG.md) for release notes.

## Technical overview

- Single-file application: `index.html`, with embedded HTML, CSS and JavaScript.
- No build step, package installation or application server required.
- QR encoder bundled in the HTML for offline use.
- JSON backup format identifier: `gem-alternatives-register`; current internal schema version: `11` (not the public application release number).
- Static deployment: GitHub Pages from the repository root.

## Licence and acknowledgements

See [LICENSE](LICENSE) for the proposed MIT licence for the original project code, subject to the copyright holder adopting it. The bundled QR encoder is based on work by Kazuhiko Arase and the qrcode-terminal adaptation; retain all applicable third-party copyright and licence notices in redistributed copies. GeM and its associated marks belong to their respective owners. This independent project is not affiliated with or endorsed by GeM or the Government of India.
