# TODO

Known defects and parked work in `ex_cldr_units`. The library is in maintenance mode (see `STATUS.md`): defects users report are fixed and released, while defects found in review are recorded here and deferred, because development time goes to Localize. An item is revived when someone reports it.

## Deferred

* [ ] **Drop the `digital_token ~> 1.0` pin** — v3.20.5 pinned it to avoid digital_token 2.x's `json_polyfill` problem on OTP 26, fixed in digital_token 2.1.1. `lib` never calls it, so the pin only stops an app that needs digital_token 2.x from using `ex_cldr_units`. Found in review 2026-11-08, not reported.

* [ ] **Display names for every unit** — support any unit in `Cldr.Unit.display_name/1`. Parked by maintenance mode.

* [ ] **Generic unit `:unit`** — fix the use of the generic unit `:unit`. Parked by maintenance mode.

* [ ] **Scalar unit math** — multiplication and subtraction with a scalar should work. Parked by maintenance mode.

* [ ] **Unit math with powers** — math with powers should work, including `pown` notation for powers beyond square and cubic. References: [P2981R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2981r1.html) and [units(1)](https://linux.die.net/man/1/units).

* [ ] **Unit coverage questions** — which units are translatable in every locale (the canonical list), how to localise a unit a locale has no translation for, where to find the measurement system of a unit with no conversion, and what CLDR's new unit systems are for. Open design questions, parked by maintenance mode.
