---
name: ARR
description: Models on how to calculate ARR
---

## Must-Follow Field Usage Patterns

- Use `current_arr - contract_arr` for uncommitted ARR — do not use difference of sums
- Filter `mtr_monthly_arr_target_performance` by `target_category_name` AND `cat_contract_type` AND `financial_product_category`
- When asked about SS / self-serve / PLG ARR, filter for `financial_product_category = 'all_excl_compute'`
- For customer/logo targets, use `mtr_monthly_arr_target_performance.target_category_name = 'Total Logos'` not `'New Logos'`

## Choosing the Right Model

| Question | Model |
|----------|-------|
| What is total ARR this month? | `fct_monthly_arr` |
| What is net new ARR this month? | `fct_monthly_arr` (current month ending - prior month ending) or the semantic layer metric `arr_net_new` |
| How much did we expand / contract / churn / land this month? | `fct_monthly_customer_arr_movements` |
| Which products drove expansion for a customer? | `fct_monthly_customer_product_arr_movements` |
| How are we pacing against targets? | `mtr_monthly_arr_target_performance` |
