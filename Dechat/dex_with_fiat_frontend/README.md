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
