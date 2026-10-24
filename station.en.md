# Station

[Русский](station) · [Documentation](README.en) · [Recording from the board](recorder.en)

## Run

Python 3 is required. No third-party libraries are needed. From the [repository](https://github.com/alleksr/fermozavr-diy) root:

```sh
python3 station/server.py
```

Open `http://127.0.0.1:8321`. By default the server listens only on this computer. Stop it with `Ctrl+C`.

Set `FVZ_PORT` to change the port or `FVZ_DB` to change the database path. By default the database is created at `station/data/station.sqlite`. Keep it if you want the reading log and the dashboard layouts.

For a Wi-Fi board, the page has to listen on the network address: `FVZ_HOST=0.0.0.0`. Any device on that network can then post a row. The intake has no password. USB and Bluetooth do not need this. The link is chosen on the [recorder](recorder.en) page.

## Readings

Enter a row in the page form or send JSON to `POST /api/readings`. The server accepts a single object, an array of objects, or an object containing a `readings` array. Each row requires `sensor_id`, `quantity`, `unit`, and a numeric `value`. `node_id` defaults to `station`. Optional fields are `observed_at`, `experiment`, and `note`.

| `quantity` | `unit` |
| --- | --- |
| `air_temperature` | `celsius` |
| `relative_humidity` | `percent_rh` |
| `reference_temperature` | `celsius` |

Other routes serve page state, the reading log, and dashboard settings. Their implementation is in [`station/server.py`](https://github.com/alleksr/fermozavr-diy/blob/main/station/server.py).
