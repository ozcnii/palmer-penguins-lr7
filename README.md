# Palmer Penguins: аналитический мини-проект

Лабораторная работа № 7 по дисциплине «Инструментальные средства анализа данных». Студент — Фокин Евгений Андреевич, группа 6403.

## Вопросы исследования

1. Как различается масса пингвинов между видами и между самцами и самками внутри каждого вида?
2. Как длина ласты связана с массой тела и сохраняется ли эта связь внутри каждого вида?

## Данные

Используется подготовленная авторами версия [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/): `penguins.csv`, 344 наблюдения и восемь столбцов. Полная исходная версия `penguins_raw` в проекте не используется.

Измерения собраны Kristen Gorman и Palmer Station LTER в 2007–2009 годах. Данные опубликованы по лицензии CC0. [Описание полей](https://allisonhorst.github.io/palmerpenguins/reference/penguins.html).

Файл закреплён за коммитом источника `156daa4301838d9fdcc5b018b29b9149bf975552`:

- [CSV](https://raw.githubusercontent.com/allisonhorst/palmerpenguins/156daa4301838d9fdcc5b018b29b9149bf975552/inst/extdata/penguins.csv).
- Размер: 15 241 байт.
- SHA-256: `f204db2c753b0937caac3cb35258562c14f073e4bbc76be24b4c51ce22767a93`.

## Версионирование данных

Код и описание проекта хранятся в Git, а CSV подключён через DVC согласно заданию. Разделение позволяет менять версии данных без добавления их полных копий в историю Git. Файл `data/raw_dataset.csv.dvc` хранит контрольную сумму, размер и расположение данных, связывая их версию с коммитом проекта.

Выполнены `dvc init` и `dvc add data/raw_dataset.csv`. Затем через `dvc import-url --no-download` в тот же `.dvc`-файл добавлена ссылка на CSV в фиксированном коммите авторов. Поэтому `dvc pull` получает файл из публичного источника без отдельного DVC remote и без авторизации; данные остаются вне Git этого проекта. Для скачивания требуется доступ к `raw.githubusercontent.com`; доступность источника остаётся внешней зависимостью.

## Получение проекта и данных

Требуются Git, Python 3.10+ и доступ к сети. Команды для терминала или среды Colab:

```bash
git clone https://github.com/ozcnii/palmer-penguins-lr7.git
cd palmer-penguins-lr7
python3 -m pip install -r requirements.txt
dvc pull
```

После `dvc pull` появляется `data/raw_dataset.csv`. Проверить контрольную сумму можно командой:

```bash
python3 -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('data/raw_dataset.csv').read_bytes()).hexdigest())"
```

При первом скачивании DVC сообщает `No remote provided and no default remote set`, затем `1 file fetched and 1 file added`: в этой конфигурации файл получается из URL импорта, а отдельный remote не настроен.

`requirements.txt` пока содержит только DVC 3.67.1. Зависимости анализа и инструкция запуска notebook будут добавлены вместе с самим notebook.

## Структура

```text
.dvc/
data/
    .gitignore
    raw_dataset.csv.dvc
notebooks/
README.md
requirements.txt
.gitignore
.dvcignore
```

## Состояние работы

Созданы базовая структура и DVC-описание источника данных. В чистом клоне проверено получение CSV через `dvc pull` с пустым локальным кешем и совпадение SHA-256. Notebook с обработкой и анализом, графики и выводы ещё не созданы; запуск в Google Colab пока не проверен.
