# Monthly Budget Tracker

A lightweight, browser-based dashboard for recording and visualizing monthly expenses by category. Start with an empty dashboard and create your own spending categories as needed. All calculations are performed locally, and no account, server, database, or internet connection is required.

## Features

- Record expenses month by month across multiple categories.
- Add custom categories such as Rent, Travel, Utilities, or Shopping.
- Automatically calculate monthly totals, average spending, highest monthly spending, and changes from the previous recorded month.
- Visualize individual categories and overall spending in an interactive line chart.
- Edit or delete existing monthly records without creating duplicates.
- Display amounts in one of several supported currencies.
- Export your history to CSV for analysis in spreadsheets or other tools.
- Download a JSON backup and restore it on another browser or device.
- Save entries in browser local storage automatically.

The application starts with **no expense history and no predefined categories**. All categories are created by the user.

## Dashboard previews

The following **illustrative previews** show the dashboard and history after entering six months of fictional example data and three user-created categories. The live application starts empty. The previews are illustrative renders, not browser screenshots.

### Spending dashboard

![Monthly budget dashboard with custom categories, sample monthly amounts, summary cards and an expense trend chart](dashboard-preview.png)

### Monthly history and exports

![Example monthly expense history showing editable user-created categories and calculated totals](history-preview.png)

## Getting started

1. Download or clone this repository.
2. Open `Monthly_Budget.html` in a modern browser, such as Chrome, Edge, Firefox, or Safari.
3. The tracker is ready to use. There are no dependencies to install.

You can also publish the repository as a static website. Open `Monthly_Budget.html` at the published path. If you need it to open automatically at the root of a GitHub Pages site, you may optionally rename the deployed copy to `index.html`.

## How to use

### Record expenses

1. Create at least one custom category using **+ Add category**.
2. Select a month.
3. Enter the total amount spent in each relevant category for that month.
4. Leave a category blank if you have not recorded its amount. Enter `0` to explicitly record zero spending.
5. Review the calculated total and click **Add month**.

The summary cards, chart, and history table update immediately. The next month is selected automatically.

### Add a custom category

1. Enter a name in **Custom category**, for example `Travel`.
2. Click **+ Add category**.
3. The new field appears in the monthly form and is included in the chart, history, and exports.

Category names are case-insensitive for duplicate detection. Names may be up to 40 characters long. You can add up to 100 categories.

### Edit or delete a month

- Select an existing month or use **Edit** in the history table; the current amounts are populated automatically.
- Change the amounts and click **Update month**. The existing record is replaced rather than duplicated.
- Use **Delete** to remove an entire month's expenses after confirming.

If you leave a category blank while editing, its previously recorded amount for that month is removed.

### Explore the line chart

- Hover over or tap the graph to see amounts for a specific month.
- Click a category in the chart legend to toggle its line.
- The **Total** line includes all recorded categories, regardless of which lines are visible.
- A blank month or unrecorded category creates a gap instead of being treated as zero.

### Choose a currency

Use the currency selector at the top of the dashboard. INR is the default. USD, EUR, GBP, CAD, AUD, SGD, JPY, and AED are also available.

Currency selection changes the display format only: it does **not** perform exchange-rate conversions. Use a consistent currency for your entries.

### Export and back up your data

| Button | Purpose |
| --- | --- |
| Export CSV | Download the monthly history, including category amounts and calculated totals, for spreadsheet analysis. |
| Backup data | Download a JSON file containing categories, currency, and all records. |
| Restore backup | Import a previously downloaded JSON backup and replace the current tracker data. |

**Important:** Browser storage is specific to the browser, device, profile, and website or local file location. Entries may disappear if browser storage is cleared, private browsing is used, or the HTML file is moved. Keep regular JSON backups. CSV exports are intended for analysis; use the JSON backup to restore the application.

## Customize the layout and colours

Open `Monthly_Budget.html` in your preferred text editor (such as VS Code). Look for the CSS section starting with the following comment:

```css
/* THEME: change these variables to customize the appearance. */
:root {
  color-scheme: dark;
  --bg: #0b111b;
  --panel: #121c2b;
  --surface: #0c1523;
  --surface-raised: #1b2a3c;
  --border: #263448;
  --text: #edf3fb;
  --muted: #93a4ba;
  --accent: #83a4ff;
  --accent-text: #0b1729;
  /* More chart and status colours follow. */
}
```

Edit the colour values without changing the variable names. Save the HTML file and refresh the browser.

| Variable | Controls |
| --- | --- |
| `--bg` | Page background |
| `--panel` | Dashboard cards, sections and panels |
| `--surface` | Inputs, chart legend and tooltips |
| `--surface-raised` | Secondary buttons and table hover state |
| `--border` | Borders between components |
| `--text` | Main text colour |
| `--muted` | Secondary text and chart axis labels |
| `--accent` | Primary buttons and focus outlines |
| `--accent-text` | Text on primary buttons |
| `--success` / `--danger` | Success and error messages |
| `--grid` | Chart grid lines |
| `--total` | Total expense line |
| `--series-1` to `--series-6` | Colours of the first six categories |

Further custom categories receive automatically generated chart colours. To customize those, edit the `palette` function in the JavaScript.

### Example: Light theme

Replace the entire existing `:root` theme block with the following:

```css
:root {
  color-scheme: light;
  --bg: #f3f6fb;
  --panel: #ffffff;
  --surface: #f8fafc;
  --surface-raised: #e7edf6;
  --border: #ccd6e4;
  --text: #172338;
  --muted: #52627a;
  --accent: #285ad7;
  --accent-text: #ffffff;
  --success: #087a62;
  --danger: #a62e35;
  --grid: #dce4ee;
  --total: #285ad7;
  --series-1: #b45309;
  --series-2: #087a62;
  --series-3: #7c3aed;
  --series-4: #936300;
  --series-5: #0369a1;
  --series-6: #be185d;
}
```

For a matching mobile browser toolbar, update the `theme-color` meta tag near the top of `Monthly_Budget.html` to match the new `--bg` value.

The tracker intentionally starts with an empty category list. Add categories directly in the interface; no code changes are needed. You can change the default currency in the JavaScript `freshState()` function using its `currency` property. Changes to the initial settings apply to a fresh tracker; existing browser data will continue to use saved settings. Back up any existing data before clearing browser storage.

## Project structure

```text
monthly-budget-tracker/
├── Monthly_Budget.html   # Complete HTML, CSS, and JavaScript application
├── README.md             # Documentation and customization guide
├── dashboard-preview.png # Illustrative dashboard preview
└── history-preview.png   # Illustrative monthly history preview
```

## Technologies

- **HTML5** — semantic forms and history table.
- **CSS3** — responsive layout and configurable theme variables.
- **Vanilla JavaScript** — input validation, aggregation, category management, browser persistence, and file export/import.
- **Canvas API** — interactive line chart without a third-party chart library.
- **Web Storage API (localStorage)** — device-local persistence.
- **CSV and JSON** — portable data exports and backups.

## Data model

Each category has a stable ID. Each month stores a map of category IDs to amounts. Monthly totals are derived rather than stored redundantly.

For example, a JSON backup may look like this fictional example:

```json
{
  "version": 1,
  "currency": "INR",
  "categories": [
    { "id": "housing-demo", "name": "Housing" },
    { "id": "transport-demo", "name": "Transport" },
    { "id": "leisure-demo", "name": "Leisure" }
  ],
  "records": [
    {
      "month": "2027-01",
      "amounts": {
        "housing-demo": 12500,
        "transport-demo": 2500,
        "leisure-demo": 1600
      }
    }
  ]
}
```

This sample is documentation only; the application never preloads these amounts.

## Privacy and limitations

- The tracker does not send expense data to a server or external analytics service.
- Local storage and exported backups are not encrypted. Do not use this application to store payment credentials or sensitive financial identifiers.
- There is no sign-in, cloud sync, automatic bank integration, or real-time exchange-rate conversion.
- Expense inputs are monthly totals, not individual transactions.
- Averages are calculated over recorded months only. Unrecorded months are not treated as zero.
- Browser local storage can be disabled or cleared; use JSON backups to avoid data loss.
- This release uses a new browser-storage key so it starts clean; to bring data from the preceding generic tracker into this version, export a JSON backup from that tracker and restore it here.

## Test checklist

Use a new browser profile or a fresh tracker state to verify the following:

- [ ] The initial dashboard has no categories or monthly expenses.
- [ ] Adding a custom category adds a new input, table column, and chart line.
- [ ] Invalid or negative amounts are rejected.
- [ ] Adding a month calculates its total correctly.
- [ ] Editing a month updates it without creating a duplicate.
- [ ] Reloading the page preserves data when local storage is available.
- [ ] Deleting a month updates the dashboard.
- [ ] CSV export contains the recorded amounts and monthly totals.
- [ ] JSON backup and restore preserve categories, currency, and records.
- [ ] The theme and layout remain readable on mobile and desktop.

