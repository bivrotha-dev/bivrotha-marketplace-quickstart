# Bivrotha marketplace quickstart

A workspace as code for a resale marketplace: a seller app and a shop, two sources, two custom events and three audiences, applied with the Bivrotha CLI.

## What it shows

1. **Two properties, one per surface.** `seller-app` and `shop`, never one per store; the store is a group (see the marketplace guide on bivrotha.com/docs/guides/marketplaces).
2. **Standard events need no schema.** Sign-up, subscription, listing and buyer events are in the standard vocabulary; only `marketplace_connected` and `feature_first_used` are declared.
3. **Audiences as definitions.** `paying-sellers` (a subscription started in the last year and not cancelled), an optional `trialing-sellers` for orgs that run trials, and `sneaker-buyers`.

## Run

```sh
export BIVROTHA_TOKEN=...   # a management token with config write access
export BIVROTHA_ORG=...     # your organization id
bivrotha plan  bivrotha.yaml --api https://app.bivrotha.com/api/v1
bivrotha apply bivrotha.yaml --api https://app.bivrotha.com/api/v1 --yes
```

`apply` is idempotent: a second run with no edits plans nothing. `--prune` also deletes live resources missing from the file, so delete `trialing-sellers` from the file and apply with `--prune` if you run no trials.

## Environment

`BIVROTHA_TOKEN` and `BIVROTHA_ORG` only. Nothing is read from the file system and no secret belongs in `bivrotha.yaml`.

## Limitation

The audiences need at least 50 members (`kMin`) before sizes and previews are shown, and `trialing-sellers` is empty unless your server sends `subscription_started` with `trial: true`.
