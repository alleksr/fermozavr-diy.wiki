# Станция

[English](station.en) · [Документация](Home) · [Запись с платы](recorder)

## Запуск

Нужен Python 3. Сторонние библиотеки не требуются. Из корня [репозитория](https://github.com/alleksr/fermozavr-diy):

```sh
python3 station/server.py
```

Откройте `http://127.0.0.1:8321`. По умолчанию сервер слушает только этот компьютер. Остановить его можно `Ctrl+C`.

Порт меняется переменной `FVZ_PORT`, путь к базе — `FVZ_DB`. По умолчанию база создаётся в `station/data/station.sqlite`. Её стоит сохранить, если нужны журнал и раскладки дашбордов.

Чтобы плату пустить по Wi‑Fi, страница должна слушать адрес сети: `FVZ_HOST=0.0.0.0`. Тогда строку может прислать любое устройство в этой сети. Пароля у входа нет. USB и Bluetooth этого не требуют. Как выбрать путь, написано на странице [записи с платы](recorder).

## Показания

Строку можно вписать формой на странице или отправить JSON-запросом `POST /api/readings`. Сервер принимает один объект, массив объектов или объект с массивом `readings`. У каждой строки должны быть `sensor_id`, `quantity`, `unit` и числовое `value`. `node_id` по умолчанию равен `station`. Необязательные поля: `observed_at`, `experiment`, `note`.

| `quantity` | `unit` |
| --- | --- |
| `air_temperature` | `celsius` |
| `relative_humidity` | `percent_rh` |
| `reference_temperature` | `celsius` |

Остальные адреса обслуживают состояние страницы, журнал и настройки дашбордов. Они описаны в [`station/server.py`](https://github.com/alleksr/fermozavr-diy/blob/main/station/server.py).
