# algorithmic-ai

## Phase 1 — Algorithm Improvement Algorithm

**Единственная первоначальная задача: создать алгоритм улучшения существующего алгоритма.** Не строим AGI и не обучаем отдельную модель на этом этапе.

- [Основной метаалгоритм / Algorithm Improvement Algorithm](algorithm-improvement.md) — контракт, декомпозиция, поиск аналогов, преобразования, проверка и повторение.
- [Полный каталог исходных методологий / Source inventory](methodology-index.md) — все 53 Markdown-файла исходного репозитория, с указанием непосредственно используемых методов.

```mermaid
flowchart TD
 A["Исходный алгоритм"] --> B["Цель, ресурсы и ограничения"]
 B --> C["Разбор операций и измерения"]
 C --> D["Поиск готовых аналогов"]
 D --> E["Создание улучшенного кандидата"]
 E --> F{"Корректность и выигрыш подтверждены?"}
 F -->|Да| G["Сохранить новую версию"]
 F -->|Нет| H["Отклонить и сменить гипотезу"]
 G --> C
 H --> D
```

Цикл ограничивается бюджетом и условиями остановки. Если улучшения нет, возвращаем лучшую проверенную версию. Статус: спецификация v0.1; контроллер и эксперименты не реализованы.


## FNA — постоянная функция, сменяемая рабочая память (16.12.2026)
[Каноническая спецификация FNA/1](https://github.com/denis-linux/AGI/blob/main/FUNCTIONAL-NEUROPROCESSOR-ARCHITECTURE.md). Нейропроцессор сохраняет основную функцию и проверенные базовые навыки, но получает новый доступный опыт. LLM2 управляет рабочей памятью: KEEP/EVICT/LOAD, выбор источников, детализация, поиск пробелов. Контроллер проверяет права, оригиналы, закреплённые факты и бюджет. EVICT исключает из prompt, не удаляет архив. Для недостатка информации — запрос памяти, для недостатка способности — обращение к специалисту. Простой поиск и проверенный алгоритм могут использовать программный fast path. Это способ снабжения текущих алгоритмов опытом, не изменение их назначения, не изменение весов и не новая реализация. Проверка кандидатов и ограничения остаются обязательными.

## External algorithm discovery
Use [algorithm-factory extractor](https://github.com/denis-linux/algorithm-factory/blob/main/tools/analyze_algorithms.py) to index external libraries. Retrieve candidates by goal, inputs/outputs, mechanism and constraints; inspect original source; propose minimal adaptation; compare against baseline on independent tests; register only validated improvements in algorithm-factory according to AGENTS.md. Static metadata is not proof of correctness. Budget and rollback required.
