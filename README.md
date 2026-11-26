# dbt-test-one

dbt project `dbt_test_one`, deployed to Snowflake as a DBT PROJECT object.

## How changes flow

| You do | What happens |
|---|---|
| Open a PR into `dev` | `dbt parse` and a check of `schedules/*.yml` (no Snowflake connection) |
| Merge into `dev` | Deployed to the dev environment, schedules from `schedules/dev.yml` applied |
| Open a PR from `dev` into `prod` | Same checks; PRs into `prod` must come from `dev` |
| Merge into `prod` | Deployed to the prod environment, schedules from `schedules/prod.yml` applied |

Work on a branch created from `dev`. Never commit straight to `dev` or `prod`.

## Hotfixes

Branch from `prod`, PR into `prod`, then merge `prod` back into `dev` right away so the branches don't drift.

## Scheduling runs

Edit `schedules/dev.yml` or `schedules/prod.yml` (the format is explained in the files) and merge.
