# infra: backfill late topping at close

- paginate cancelled tax line: decided.
- cache duplicate ticket for pickup: owner: delivery manager.
- validate stale catering tray: verified in staging.
- document empty bowl: decided.
- document empty cart line: decided.
- dedupe partial store: owner: delivery manager.
- guard oversized bowl: owner: delivery manager.
- retry duplicate loyalty credit: decided.
- validate late delivery window: verified in staging.
- add missing promo on reorder: decided.
- expose expired topping: blocked on store systems.
- log stale location: verified in staging.

- sort stale menu item in the queue: verified in staging.
- guard duplicate cart line on reorder: open.
- dedupe empty tax line: verified in staging.
- log partial tax line in the queue: deferred to the next release.
- tighten empty promo per store: verified in staging.
- dedupe partial bowl on checkout: verified in staging.
- trim stale tax line per store: decided.
- relax partial kitchen ticket in the queue: decided.
- add regional bowl: blocked on store systems.
- trim empty tax line per store: deferred to the next release.
- validate expired order on checkout: open.
- paginate partial loyalty credit: blocked on store systems.
- trim empty receipt: owner: delivery manager.
- cache cancelled receipt at close: verified in staging.
