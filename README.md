# DataBridge

[![tests](https://github.com/KudoYosimoto/DataBridge/actions/workflows/test.yml/badge.svg)](https://github.com/KudoYosimoto/DataBridge/actions/workflows/test.yml)

Команда в терминале: читает CSV, JSON, XML и Excel, проверяет строки по конфигу и переводит их в другой формат. Node.js.

Неверная строка в результат не попадает. Ошибки пишутся отдельно: в консоль, в CSV и в HTML. Вложенные JSON и XML не читаются: конфиг описывает одну строку, не дерево.

Смотреть код в таком порядке:

1. `src/index.js` — команды `validate`, `convert`, `stats`.
2. `src/readers` — файл становится массивом строк.
3. `src/validators` — правила из конфига.
4. `src/converters` — переименование полей и правки значений.
5. `src/writers` — запись в другой формат.

226 тестов: чтение, запись, проверка, команды.

## Как запустить

Нужен Node.js 22.12 или новее.

```bash
npm install
node src/index.js --help
```

Проверить файл:

```bash
node src/index.js validate samples/input/users.csv
node src/index.js validate samples/input/products.json --config samples/configs/products.json
```

Перевести CSV в JSON:

```bash
node src/index.js convert samples/input/users.csv --to json --config config/schema.yaml --output samples/output/users.json
```

На выходе также `xml` и `xlsx`. Сводка по файлу: `node src/index.js stats samples/input/users.csv`.

Для CSV без стандартной запятой есть `--delimiter`, `--no-header` и `--headers`:

```bash
node src/index.js validate samples/valid.csv --config config/example.yaml --delimiter ";"
node src/index.js validate samples/headerless.csv --config config/example.yaml --no-header --headers "id,name,email,age,birth_date"
```

Проверить тесты:

```bash
npm test
```

## Конфиг

YAML или JSON. Три секции: `fields` — правила, `mapping` — новые имена полей, `transformations` — правки значений.

```yaml
fields:
  name:
    type: string
    required: true
    min_length: 2
    max_length: 50
  email:
    type: string
    required: true
    pattern: '^[^\s@]+@[^\s@]+\.[^\s@]+$'
    unique: true
  age:
    type: integer
    required: true
    min: 18
    max: 100

mapping:
  name: fullName

transformations:
  fullName:
    type: trim
  email:
    type: lowercase
```

`fields` можно задать и списком, по полю на объект. Пример: `config/example.yaml`.

Типы: `string`, `integer`, `float`, `date`, `boolean`. Правила: `required`, `min`, `max`, `min_length`, `max_length`, `pattern`, `unique`. Правки: `uppercase`, `lowercase`, `trim`, `replace`, `timestampToDate`.

## Лицензия

[MIT](LICENSE).
