# Sales Operations Metrics Specification

## Revenue Metrics

| Metric | Definition | Formula | Frequency |
|---|---|---|---|
| Booked deal value | Total deal value for Closed Won deals in the reporting period; not recognized revenue | SUM(final_close_amount) for eligible Closed Won deals in the period | Weekly, Monthly |
| Pipeline Value | Total value of active deals | SUM(deal_amount) WHERE stage NOT IN (closed) | Weekly |
| Weighted Forecast | Pipeline value adjusted by stage probability | SUM(deal_amount * probability / 100) | Weekly |
| Avg Deal Value | Mean value of Closed Won deals | AVG(final_close_amount) WHERE stage='Closed Won' | Monthly |
| Avg Discount % | Mean discount from proposal to close | AVG((locked_proposal - close_amount) / locked_proposal * 100) | Monthly |

## Conversion Metrics

Calculate ratios on a defined lead cohort within a specified observation window. Report completed demos per eligible lead separately from the qualified-to-demo rate.

| Metric | Definition | Formula |
|---|---|---|
| Lead → Qualified Rate | % of leads that pass ICP filter | qualified / total_leads * 100 |
| Demo Conversion | % of qualified leads that complete a demo | demo_completed / qualified * 100 |
| Proposal Conversion | % of demos resulting in a proposal | proposal_sent / demo_completed * 100 |
| Win Rate | % of closed deals that are Won | closed_won / (closed_won + closed_lost) * 100 |
| Lead to Close Rate | % of all leads that reach Closed Won | closed_won / total_leads * 100 |

## Velocity Metrics

| Metric | Definition | Formula |
|---|---|---|
| Sales Cycle (days) | Days from lead creation to close date | AVG(DATEDIFF(close_date, lead_created_date)) WHERE stage='Closed Won' |
| Time to First Contact | Hours from source submission to first logged human contact | Average elapsed seconds between those events divided by 3,600; report missing timestamps separately |
| Stage Velocity | Days spent in each pipeline stage | AVG(DATEDIFF(exit_timestamp, entry_timestamp)) per stage |

## Setting Targets

Measure the baseline for the team's actual funnel and segment. Use the same event definitions, time windows, and eligible population to agree on targets.
