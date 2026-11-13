# Raw answers

What a `distilx_call_endpoint` answer with `raw: true` holds, for every kind of artifact.

## Shape

`results`, `columns` and `row_counts` are keyed by response table, and `truncated` and `warnings` cover the whole answer. A table is cut when `row_counts[<table>]` exceeds the rows returned. `truncated` covers every table of the answer, so never use it for one table.

## Failures

A successful answer can still hold failures, each shown in DistilX's words:
- a column in `columns[<table>]` with an `error`, whose values are left out of the rows;
- a warning starting `computation outlasted`, the timeout. Other warnings are not failures.

## Access banner

- On a private project, except on a private branch, the artifact holds the `share_link` and `expires_at` from `distilx_share_project`.
- When a call fails with a message containing `access_denied: `, the artifact shows one banner naming the project.
- With a `share_link` before its `expires_at`, the banner offers the link with its expiry, to open and accept in DistilX and then reload. Otherwise it says to ask the author.
