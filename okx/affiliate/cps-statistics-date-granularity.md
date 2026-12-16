## CPS statistics date granularity

The following rules apply to the custom statistics windows of `GET /api/v5/affiliate/invitee/list` and `GET /api/v5/affiliate/performance/summary`:

- `begin` and `end` are Unix timestamps in milliseconds. For statistics, the server extracts the calendar date of each timestamp in **UTC** and discards its time of day.

- Statistics are selected by date, including both the start and end dates. These parameters do not support an arbitrary intraday trading or commission window. In particular, `end` is not an exclusive upper bound: midnight on the following UTC date selects that following date as well.

- UTC is used to extract the requested date labels; this does not redefine the underlying business-day statistics as UTC-day statistics. Business-day aggregation and preset calendar-day windows remain based on UTC+8.

Examples of custom date selection (subject to the endpoint's time-range validation):

| `begin` (UTC) | `end` (UTC) | Dates selected for statistics |
| --- | --- | --- |
| `1796256000000` (`2026-12-03T00:00:00Z`) | `1796342399999` (`2026-12-03T23:59:59.999Z`) | `2026-12-03` only |
| `1796292000000` (`2026-12-03T10:00:00Z`) | `1796295600000` (`2026-12-03T11:00:00Z`) | `2026-12-03` only, not the one-hour interval |
| `1796256000000` (`2026-12-03T00:00:00Z`) | `1796342400000` (`2026-12-04T00:00:00Z`) | `2026-12-03` through `2026-12-04`, inclusive |

The invitee-list filters `joinTimeBegin` and `joinTimeEnd` are different: they filter the relationship-established timestamp, retain the supplied time-of-day boundaries, and do not define the statistics window. The UTC date extraction described here does not apply to them.
