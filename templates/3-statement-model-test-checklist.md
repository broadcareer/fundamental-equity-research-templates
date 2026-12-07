# Timed 3-Statement Financial Model Test Audit Checklist

> Full timed workflow & accounting bridge guide: [Point72 Model Test (2026): Timed 3-Statement Guide](https://broadcareer.ai/academy/point72-model-test-3-statement-guide/)

- [ ] **Balance Sheet Check = 0.00** across all historical and forecast periods (zero hardcoded balance-sheet plugs).
- [ ] **Revenue Built Bottom-Up:** Volume x price, stores x same-store sales, or users x ARPU (never a hardcoded flat growth % without explanation).
- [ ] **Cash Flow Ties Cleanly:** Ending Cash on Balance Sheet links directly to Beginning Cash + Net Change in Cash on Cash Flow Statement.
- [ ] **Working Capital Explicit:** DSO (Accounts Receivable), DIO (Inventory), and DPO (Accounts Payable) driven cleanly with correct cash-flow signs.
- [ ] **Clean Debt & Interest Schedule:** Opening debt balance used to avoid unstable circular references under time pressure.
- [ ] **Levered vs. Unlevered FCF Separated Correctly:**
  - Levered FCF (`CFO - Capex`) = `Net Income + D&A - Change in Working Capital - Capex`
  - Unlevered FCFF = `EBIT * (1 - Tax Rate) + D&A - Change in Working Capital - Capex`
  - Never subtract interest-shielded levered cash taxes from unlevered EBIT.
- [ ] **Sensitivity / Case Toggle:** At least Bear / Base / Bull cases driven by 2–3 core operating KPIs.
