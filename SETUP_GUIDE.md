# Financial Reports - setup guide

Power BI project (PBIP) with 11 report pages on one ledger. All data is fictional sample data in USD.

## Open it

1. Open `Financial_Reports.pbip` in Power BI Desktop.
2. If you moved the folder: Transform data > Edit parameters > set `DataFolderPath` to your `DataFiles` folder. Keep the last backslash.
3. Click Refresh, then save. The pages are empty until the first refresh.

## Pages

| Page | Answers |
|---|---|
| Executive | How is the business doing, and which entity drives it? |
| P&L Statement, Drivers, Profitability | What did we earn, what moved it, where is the margin? |
| Planning | Where will the year land? Three sliders test a scenario on the months to go. |
| Balance Sheet | What do we own and owe? |
| Cash Flow | How did profit turn into cash? |
| Liquidity | Is there enough cash for the next 13 weeks? |
| Receivables, Payables | Who is late, and what is due? |
| Ratios & Insights | Fourteen ratios against target and last year |

## How the slicers work

- **Period** picks a closing date. `DimPeriod` has no relationship: measures read it with `[As Of]`.
- **View** switches profit and cash flow between month, quarter and year to date. Balances always use the closing date.
- **Compare** switches every variance between budget and prior year. KPIs with no budget (for example overdue debt) always use prior year.

## Change a statement without touching DAX

- `DimLine.csv` holds the printed lines, their order and their type.
- `MapLineAccount.csv` says which accounts feed each line.

Add an account to `DimAccount.csv`, map it to its lines and subtotals, then refresh. The same `[Line Actual]` measure serves the P&L, balance sheet and cash flow.

Ratio targets are in `DimRatio.csv`. KPI cards are listed in `DimKPI.csv`. A new KPI also needs a branch in `[KPI Value]`.

## Sign rule

`FactGL` and `FactPlan` store debits as positive and credits as negative. `[PL Actual]` flips the sign, so income is positive. Each month and entity sums to zero.

## Replace the sample data

Keep the file and column names, and load your own rows:

- `FactGL`: monthly movements per account, entity and segment. The first date (31 Dec 2022) is the opening balance.
- `FactPlan`: scenario `Budget` for all accounts, `Forecast` for P&L accounts.
- `FactReceivable`, `FactPayable`: one row per invoice or bill. Leave `PaidDate` empty while open.
- `FactFacility`, `FactCashForecast`, `FactVolume`: loan balances, 13-week forecast, units sold.

Dates are `yyyy-mm-dd` and decimals use a point. The queries read them the same way on an Indonesian or US Windows setup.

## Built-in checks

- `[Balance Check]` must be 0.00. It shows on the Balance Sheet page.
- `[AR Open]` equals account 1100, `[AP Open]` equals account 2000, and `[Facility Drawn]` equals borrowings.

## Sample data limits

- Budgeted cash effects are simplified, so budget cash is a planning figure, not a full treasury plan.
- Entities are added together. There are no intercompany eliminations or currency translation.
- Scenario tax is a flat 24%.
