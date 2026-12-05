# Photo index

One row per photo, in the order taken. Photos live in `docs/photos/` (or are linked from an issue) and are named `YYYY-MM-DD_NNN_short-subject.jpg`, for example `2026-12-06_003_main-board-top.jpg`.

Before committing a photo, strip EXIF location data and crop or blur serial numbers and personal information.

| # | Date | File / link | Phase | Subject | Power state | Notes |
|---:|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

## Column guide

- **Phase:** the [characterization](CHARACTERIZATION.md) phase the photo was taken in (0, 1 or 2).
- **Subject:** what the photo shows, specific enough to find the part again (for example "J3 connector close-up, pin 1 marked").
- **Power state:** `Plugged in, enclosure closed` (Phase 0 only), `Unplugged, discharged`, or the bench supply setup for Phase 2.
- **Notes:** markings visible, what the photo does not show, or the connector/inventory row it supports.
