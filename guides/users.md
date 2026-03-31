---
name: Users
description: Guidance on user-related models, role analysis, and active user calculations
---

## Choosing the Right User Model

There are three core models for user analysis. Each serves a different purpose:

| Model | Grain | Best For |
|-------|-------|----------|
| `dim_users` | One row per user per instance | Current user attributes, filtering, joining |
| `fct_daily_user_activity` | One row per user per instance per day | Activity metrics, engagement trends, seat utilization |
| `fct_user_updates` | One row per state change per user per instance | Role change history, provisioning timeline, SCD analysis |
