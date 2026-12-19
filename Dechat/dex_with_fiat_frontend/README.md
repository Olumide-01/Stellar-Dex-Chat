# DEX with Fiat Frontend

## Settlement-window estimates

Before a payout is confirmed, the frontend displays a corridor-aware settlement
estimate derived from the supported provider's calendar data.

### User-visible behavior

- The estimate is shown on the payout confirmation step, before the user
  confirms the payout.
- The estimate always identifies the applicable time zone (for example,
  `UTC` or the provider's corridor time zone) so the window is unambiguous.
- The displayed window is explicitly labeled as an **estimate**, not a
  guarantee.
- When calendar data for the corridor is unavailable, the UI shows an
  "unavailable" / "unknown" state instead of a fabricated or promised window.
  No false settlement promise is shown.
- Weekend and non-business-day corridors are reflected using the provider
  calendar data rather than assuming next-business-day settlement.

### Operator configuration

- Settlement estimates rely on the supported provider's calendar data. Ensure
  the provider calendar source is configured and reachable for the corridors
  you support.
- If the calendar source is not configured or fails to respond, the frontend
  degrades to the unavailable state described above; no configuration is
  required to enable that fallback.
- Time zone shown in the estimate comes from the provider calendar data for the
  corridor. Keep provider calendar data current so the displayed time zone and
  windows remain accurate.

### Tests

Focused automated coverage verifies:

- Corridor-specific success cases, including weekend handling.
- Calendar-data failure cases, confirming the unavailable state is shown and
  no false promise is rendered.

## Payout fee breakdown

Wherever the underlying quote provides fee components, the payout confirmation
step presents each fee source separately instead of collapsing them into a
single opaque number.

### User-visible behavior

- Platform, FX, provider, and network fees are each shown as their own line
  item when the quote supplies that component.
- The displayed total reconciles exactly to the quote total; the breakdown is
  derived from the quote values (including rounding) rather than recomputed
  independently.
- When a fee component is not provided by the quote, it is labeled as
  unavailable (for example, "Not provided") rather than being assumed to be
  zero.
- The breakdown is only shown for quotes that carry per-source fee data; quotes
  without it continue to display the total as before.

### Operator configuration

- No additional configuration is required. Fee components are read from the
  quote returned by the supported provider; ensure the provider quote response
  includes the per-source fee fields for the corridors you support.
- If a provider omits a fee component, the UI surfaces it as unavailable rather
  than inferring a value.

### Tests

Focused automated coverage verifies:

- Rounding behavior so the displayed breakdown total reconciles exactly to the
  quote total.
- Missing fee components are labeled as unavailable rather than treated as
  zero.
