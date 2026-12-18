# Прогноз доли выкупа заказа в Lamoda

## Данные и запуск

В папке `data/` лежат позиции заказов со статусами (`project_orders.parquet`) и каталог товаров (`products.parquet`).

Установите зависимости из корня проекта на Python 3.12. На macOS сначала установите OpenMP командой `brew install libomp`.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Откройте `ML model/main.ipynb`, выберите ядро из `.venv` и запустите все ячейки по порядку.

## Результаты

| Период | MAE |
|---|---:|
| Кросс-валидация, май–октябрь 2021 | 0,224379 |
| Контроль, ноябрь–декабрь 2021 | 0,230961 |
| Тест, 1 января – 18 марта 2022 | 0,237357 |
