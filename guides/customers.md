---
name: Customers
description: Understanding types of customers
---

## Must-follow Field Usage Patterns to know

- Use `author_seat_feature_set` for customer plan/tier analysis
- Use `account_segment_type` for prospect and firmographic segmentation
- Use `cat_domain_type = 'business'` for business domains

## Self-Serve Customers

### Must-follow Field Usage Patterns to know

- Use `cat_contract_type = 'self_serve'` not `IS_SELF_SERVE_CHECKOUT` for self-serve identification
- Use `is_direct_onboard = False` not `org_source = 'SELF_SERVE'` for self-serve orgs

## Order Form/ Contract Customers

### Must-follow Field Usage Patterns to know

- Use `cat_contract_type = 'order_form'`

# Account Segment Types
- Users can refer to `account_segment_type` of `small_midsize` as SMB, `mid_market` as MM, `enterprise` as ENT.
