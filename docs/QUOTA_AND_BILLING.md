# Unified Quota & PhonePe PG v2 Billing Model

## Plan Tiers (Shared Across Buyer, Seller & Both)
| Plan | Cost | Scan Quota | Validity | Devices |
|---|---|---|---|---|
| **Demo** | Free | `25` shared lifetime scans | Persistent across signup/delete | `1` |
| **Gold** | `₹499` | `4,000` scans | `4` months (`120` days) | `1` |
| **Diamond** | `₹1,499` | `15,000` scans | `8` months (`240` days) | `2` |
| **Micro Packs** | `₹0.59` / `+2 scans` | Cumulative (`2` packs min = `4` scans = `₹1.18`) | `4` days | `1` |

## Billing Isolation & Notifications
- Recharge transactions route via Vercel `/api/phonepe/initiate` -> PhonePe Business PG v2 OAuth checkout -> `/payment-return`.
- Completed recharges sync to AWS DynamoDB `Notification` (`type: 'payment'`) and surface inside `/admin/recharges` while excluding routine scan logs from bell noise.
