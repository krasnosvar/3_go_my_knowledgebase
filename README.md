# Go Backend Knowledge Base

Учебная база по Go backend-разработке: язык, стандартная библиотека,
конкурентность, runtime, базы данных, брокеры сообщений, прикладной system
design и базовые темы Computer Science.

Материалы собраны как практический roadmap: краткая теория, runnable-примеры,
упражнения и решения для самопроверки.

## 0. Подготовка

1. Установите Go **1.22 или новее** (корневой `go.mod` требует `go 1.22`;
   часть теории описывает изменения до Go 1.25+): <https://go.dev/doc/install>.
   Проверка: `go version`.
2. Клонируйте репозиторий. В корне лежит единый `go.mod`, поэтому любой
   пример или упражнение запускается через `go run` по пути к папке —
   из корня или из папки темы:

   ```bash
   # из корня репозитория
   go run ./1_golang/1_go_basics/01_variables_constants/03_exercises/01_var_decl
   # или из папки темы
   cd 1_golang/1_go_basics/01_variables_constants
   go run ./03_exercises/01_var_decl
   go run ./04_exercises_answers/01_var_decl_answers
   ```

3. Упражнение — это `main.go` с `TODO`-заготовкой и встроенной самопроверкой:
   в стартовом состоянии оно компилируется и печатает `FAIL`, ваша цель —
   довести до `PASS`. Решение лежит в `04_exercises_answers/NN_name_answers/`.
4. Раздел `5_testing` учит писать тесты: там упражнения — `*_test.go`-заготовки,
   которые падают (`go test` → FAIL), пока тест не написан; примеры и ответы
   проходят:
   `go test ./1_golang/5_testing/01_unit_tests/02_examples/...`.
5. Для части 2 ([2_db_kafka_redis](./2_db_kafka_redis/)) нужны **Docker** и
   **Docker Compose v2** (`docker compose ...`): PostgreSQL, Kafka, Redis,
   ClickHouse и MongoDB поднимаются локальными стендами. Go-примеры там —
   отдельные модули со своими `go.mod` (запуск из их папки, первый раз
   скачиваются зависимости).
6. Проверить всё разом: `go build ./... && go vet ./...` из корня.

## Структура

- [1_golang](./1_golang/) — Go от базового синтаксиса и ООП (включая SOLID и
  паттерны проектирования) до конкурентности, runtime, testing, real-world
  backend-паттернов и алгоритмов.
- [2_db_kafka_redis](./2_db_kafka_redis/) — PostgreSQL, Kafka, Redis,
  ClickHouse, MongoDB, Docker Compose стенды и практические задания.
- [3_system_design](./3_system_design/) — прикладной System Design для
  Go-бэкенда (в связке с канонической базой DevOps/SRE): архитектура сервисов
  и API, производительность и кэширование, распределённые компоненты и сквозные
  кейсы собеседований.
- [other](./other/) — небольшие заметки по общим темам: кодировки, endianness,
  сериализация, процессы, сигналы, время и часовые пояса.

## Формат разделов

Большинство тем устроены по одному шаблону:

- `01_theory/` — краткая теория без лишней воды;
- `02_examples/` — рабочие примеры, которые можно запускать;
- `03_exercises/` — упражнения от простого к сложному;
- `04_exercises_answers/` — решения для самопроверки (`NN_name_answers/`);
- `README.md` — навигация по теме.

## Как проходить

1. Начать с [1_golang](./1_golang/): основы языка, ООП-подход в Go,
   конкурентность, стандартная библиотека и testing.
2. После базового Go перейти к [2_db_kafka_redis](./2_db_kafka_redis/):
   SQL, индексы, транзакции, брокеры сообщений и кэши.
3. Параллельно изучать [3_system_design](./3_system_design/), чтобы связывать
   Go-код с архитектурными решениями: API, данные, очереди, отказоустойчивость,
   наблюдаемость.
4. Использовать [other](./other/) как справочник по темам, которые часто
   всплывают на собеседованиях и в системной разработке.

## Проверка примеров

Весь Go-код части 1 и `3_system_design` входит в корневой модуль:

```bash
go build ./... && go vet ./...
go test ./1_golang/5_testing/.../02_examples/... ./1_golang/5_testing/.../04_exercises_answers/...
```

Упражнения специально содержат `TODO`: это стартовое состояние задачи
(печатает `FAIL`), а готовые варианты лежат рядом в `04_exercises_answers/`.
Go-проекты в `2_db_kafka_redis` — отдельные модули, проверяются из своих папок.

## Полезные ресурсы

- [Go.dev](https://go.dev) — официальная документация Go.
- [Go by Example](https://gobyexample.com) — короткие примеры по стандартным
  темам.
- [Effective Go](https://go.dev/doc/effective_go) — идиомы и практики Go.
- [The Go Programming Language](https://www.gopl.io/) — книга Донована и
  Кернигана.
- [Exercism Go Track](https://exercism.org/tracks/go) — практические
  упражнения.
- [Go: Learn](https://go.dev/learn/) — официальный стартовый маршрут.
- [Golang Roadmap](https://roadmap.sh/golang) — интерактивная карта тем.
- [Pro Go](https://www.oreilly.com/library/view/pro-go-the/9781484273555/)
  — подробная книга по языку и стандартной библиотеке.
- [Uber Go Style
  Guide](https://github.com/uber-go/guide/blob/master/style.md) — стайлгайд
  для продакшен-кода.
- [Go Cookbook](https://go-cookbook.com) — сборник сниппетов и рецептов.
- [Исходники Go](https://cs.opensource.google/go/go) — код языка и stdlib.
- Курсы с наставником: Яндекс Практикум
  [Go-разработчик (базовый)](https://practicum.yandex.kz/go-developer-basic)
  и [продвинутый](https://practicum.yandex.kz/go-advanced),
  [Ardan Labs Ultimate Go](https://www.ardanlabs.com/training/individual-on-demand/ultimate-go-bundle/).
