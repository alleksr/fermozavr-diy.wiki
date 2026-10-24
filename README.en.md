# Fermozavr DIY documentation

[Русский](Home)

Essays and the project diary are published on [Fermozavr](https://fermozavr.ru). These pages collect what is needed to run the station and repeat an experiment.

## Sections

- [Station](station.en) — the local page, the log, and how a row is received.
- [Recording from the board](recorder.en) — how an ESP32 sends that same row over USB, Wi-Fi, or Bluetooth.
- [Readings and decisions](measurements.en) — the data format, the uncertainty band, and the limits on conclusions.
- Hardware, schematics, and a parts list will be added after the node is tested.
- Test protocols will be added when an experiment can be repeated.

The page and server are in [`station/`](https://github.com/alleksr/fermozavr-diy/tree/main/station). The recorder sketch is in [`firmware/fermozavr_recorder/`](https://github.com/alleksr/fermozavr-diy/tree/main/firmware/fermozavr_recorder). This text describes the current code. Requirements and hardware may change after the tests.
