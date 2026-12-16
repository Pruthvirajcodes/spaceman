# Spaceman, wide gaps

A personal build of [anomalyco/spaceman](https://github.com/anomalyco/spaceman) with one change: screen-edge gaps (`settings.gaps.left`, `right`, `top`, `bottom`, `outer`) go up to 1024 pt instead of 128.

- `patches/wide-gaps.patch` is the change.
- `.github/workflows/build.yml` checks upstream for new tags every 6 hours, applies the patch, runs the config tests, builds the app and publishes it as release `wide-<tag>`.
- The builds have upstream's updater switched off, so they never update themselves back to the official version.
- Release zips are unsigned. Sign them yourself before running.

If upstream raises the limit itself, this fork goes away. All credit for Spaceman goes to its authors (MIT license).
