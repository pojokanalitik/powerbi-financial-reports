# Power BI Financial Reports (PBIP)

A complete set of finance reports in one Power BI project: profit and loss, balance sheet, cash flow, planning, liquidity, receivables, payables and ratios. Every page reads the same double-entry ledger, so the statements agree with each other.

It ships with fictional sample data. No database or custom visuals are needed.

![Profit and loss statement page](docs/pl-statement.png)

## Pages

| Page | Question it answers |
|---|---|
| Executive | How is the business doing, and which entity drives it? |
| P&L Statement | What did we earn against budget or last year? |
| P&L Drivers | Was it volume, price, direct cost or overheads? |
| P&L Profitability | Which segments and entities have the best margins? |
| Planning | Where will the year land, and what if we change course? |
| Balance Sheet | What do we own and owe? |
| Cash Flow | How did profit turn into cash? |
| Liquidity | Is there enough cash for the next 13 weeks? |
| Receivables | Who owes us, and how late are they? |
| Payables | What is due, and do we pay on time? |
| Ratios & Insights | Are 14 key ratios on target? |

Slicers on every page switch the entity, the closing period, the view (month, quarter or year to date) and the comparison (budget or prior year).

<details>
<summary>See all pages</summary>

| | |
|---|---|
| ![Executive](docs/executive.png) | ![P&L Drivers](docs/pl-drivers.png) |
| ![P&L Profitability](docs/pl-profitability.png) | ![Planning](docs/planning.png) |
| ![Balance Sheet](docs/balance-sheet.png) | ![Cash Flow](docs/cash-flow.png) |
| ![Liquidity](docs/liquidity.png) | ![Receivables](docs/receivables.png) |
| ![Payables](docs/payables.png) | ![Ratios & Insights](docs/ratios.png) |

</details>

## Get started

You need Power BI Desktop on Windows. The project was built with version 2.161, and older versions may not open the report format.

1. Clone or download this repository.
2. Open `Financial_Reports.pbip`.
3. Go to **Transform data > Edit parameters** and set `DataFolderPath` to the full path of your `DataFiles` folder. Keep the backslash at the end.
4. Click **Refresh**. The pages are empty until the first refresh.

To load your own data, follow [SETUP_GUIDE.md](SETUP_GUIDE.md).

## Data model

The model is a star schema with 279 DAX measures, sorted into display folders.

| Fact table | Contents | Dimensions |
|---|---|---|
| `FactGL` | Monthly ledger movements | Date, Entity, Account, Segment |
| `FactPlan` | Budget and forecast | Date, Entity, Account, Segment |
| `FactVolume` | Units sold, actual and budget | Date, Entity, Segment |
| `FactReceivable` | Customer invoices | Date, Entity, Segment, Customer |
| `FactPayable` | Supplier bills | Date, Entity, Vendor |
| `FactFacility` | Loan limits and drawn balances | Date, Entity, Facility |
| `FactCashForecast` | 13-week cash forecast | Entity, Week |

The sample data has about 38,700 fact rows. It covers four entities in USD, with actuals from January 2023 to September 2026 and a plan to December 2026.

## Techniques to reuse

**Statements defined by data.** `DimLine` lists the printed lines and `MapLineAccount` links them to accounts. One measure, `[Line Actual]`, then serves the P&L, balance sheet and cash flow. You can add or move a line without editing DAX.

**One closing date for everything.** The Period slicer uses a table with no relationships. Every measure reads the date through `[As Of]`, so moving any calculation to last year takes one filter:

```dax
PL Prior Year =
VAR PriorEnd = EOMONTH([As Of], -12)
RETURN
    CALCULATE([PL Actual], REMOVEFILTERS(DimPeriod), DimPeriod[PeriodEnd] = PriorEnd)
```

**Charts inside tables.** The bars, variance bars and sparklines are SVG images written in DAX.

**Insights that write themselves.** The text cards find the biggest drag, the late customer to call first or the weakest ratio, and they update with the slicers.

**Scenario sliders.** The Planning page tests changes in revenue, direct cost and overheads on the months still to go.

## Built-in checks

- `[Balance Check]` is zero when assets equal liabilities and equity.
- Open invoices and bills equal their ledger control accounts.
- Opening cash plus the cash flow statement equals closing cash.

In the sample data, these hold for all 21 selectable periods and all four entities.

## Limits

- Entities are added together. There are no intercompany eliminations or currency translation.
- Budgeted cash flow is simplified.
- Scenario tax is a flat 24%.
- All companies, customers, suppliers and banks are fictional.
