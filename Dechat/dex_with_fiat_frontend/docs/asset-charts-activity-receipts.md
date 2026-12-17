# Asset charts, swap activity, and receipts

Implemented for #384–#386 in `src/lib/swap/` with the
`AssetDetailPanel` component.

## Historical price charts (#384)

- `validatePriceHistoryQuery` bounds every query: ISO-8601 `[from, to)`
  range, at most 500 buckets, page size 1–200. Unbounded ranges are rejected.
- `buildPriceSeries` aligns buckets to UTC boundaries (hours, UTC days,
  Monday-start UTC weeks), so series are identical in every viewer timezone,
  including across DST transitions.
- Missing intervals are emitted as `price: null` gaps and set
  `partialHistory`; values are never interpolated or fabricated. The series
  carries `asset`, `quoteCurrency`, `interval`, and the named `source` so the
  chart labels them. `paginatePriceSeries` cursor-paginates by bucket start.

## Recent swap activity (#385)

- `decodeSwapOperation` decodes Horizon `path_payment_strict_send` /
  `path_payment_strict_receive` records into entries with transaction hash,
  ledger time, pair, sent/received amounts with full asset identifiers
  (`XLM` or `CODE:ISSUER`), and finality (`confirmed` / `failed` /
  `pending`). Operations the account is not a party to are excluded.
- `mergeSwapActivity` deduplicates by operation id, so re-ingesting the same
  page cannot double-list a swap.
- `loadSwapActivity` returns an explicit `{ status: 'error' }` result on
  failure; the panel shows a failure state instead of an empty history.

## Swap receipts (#386)

- `buildSwapReceipt` accepts only `confirmed` entries and copies amounts,
  asset identifiers, network, transaction hash, and ledger time from the
  confirmed operation — never from a client-side quote. Pending or failed
  operations throw instead of producing a "completed" receipt.
- `renderSwapReceiptText` / `downloadSwapReceipt` produce a downloadable
  plain-text receipt (`swap-receipt-<hash-prefix>.txt`).
