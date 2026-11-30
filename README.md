# Задача 4: Страница «Расписание кружков» (статический HTML/Markdown)

**Студент:** Волк С.

## Постановка

> ### 4. Страница «Расписание кружков» (статический HTML/Markdown)
>
> Две ветки правят один и тот же блок расписания: одна добавляет новые кружки в таблицу, другая меняет
> время и аудитории уже существующих строк. Смоделируйте merge-конфликт, исправьте таблицу, запушьте результат.

## Структура репозитория

```
schedule.md   # таблица расписания (здесь возникает конфликт)
index.html    # простая страница-заглушка со ссылкой на расписание
.gitignore
README.md     # этот отчёт
```

## Ветки

| Ветка | Назначение |
|-------|------------|
| `main` | основная ветка |
| `feature/add-clubs` | добавляет в таблицу новые кружки (Программирование, Театр) и счётчик «Всего кружков» |
| `feature/update-times` | меняет время и аудитории **существующих** кружков (Робототехника, Шахматы, Рисование) |

Merge-стратегия: **merge** (не rebase) — история с конфликтом остаётся видна в графе.

## Ход работы

### 1. Репозиторий и начальные коммиты

```bash
git init -b main
git add . && git commit -m "Initial commit: schedule of school clubs (table + landing page)"
git add .gitignore && git commit -m "Add .gitignore"
```

### 2. Ветка `feature/add-clubs` — новые кружки

```bash
git switch -c feature/add-clubs
# в schedule.md сразу под строкой «Рисование» добавлены «Программирование» и «Театр»
git commit -am "Add new clubs: programming (Thu) and theatre (Fri)"
# ниже таблицы добавлена строка «Всего кружков: 5.»
git commit -am "Add total clubs counter below the table"
```

### 3. Ветка `feature/update-times` — правка существующих строк

```bash
git switch main
git switch -c feature/update-times
# изменены время и аудитория у «Робототехники», «Шахмат» и «Рисования»
git commit -am "Update time and rooms of existing clubs (robotics, chess, drawing)"
```

Рисование — последняя строка таблицы: именно к ней в первой ветке «приклеены» новые строки,
поэтому правки двух веток пересекаются.

### 4. `main` тоже уходит вперёд

```bash
git switch main
# правка в шапке файла: «осенний семестр 2026» → «2026/27»
git commit -am "Fix semester label in header"
```

### 5. Remote: первый push

```bash
git remote add origin <URL репозитория на GitHub/GitLab>
git push -u origin --all
```

```
 * [new branch]      feature/add-clubs -> feature/add-clubs
 * [new branch]      feature/update-times -> feature/update-times
 * [new branch]      main -> main
```

### 6. Слияние без конфликта: `feature/update-times` → `main`

```bash
git switch main
git merge --no-ff feature/update-times
```

```
Auto-merging schedule.md
Merge made by the 'ort' strategy.
 schedule.md | 6 +++---
```

Правки в шапке (main) и в таблице (ветка) не пересекались — git справился сам.

### 7. Слияние с КОНФЛИКТОМ: `feature/add-clubs` → `main`

```bash
git merge feature/add-clubs
```

```
Auto-merging schedule.md
CONFLICT (content): Merge conflict in schedule.md
Automatic merge failed; fix conflicts and then commit the result.
```

`git status --short` показывает `UU schedule.md`. Содержимое файла с маркерами:

```text
| Кружок        | День  | Время       | Аудитория | Руководитель    |
|---------------|-------|-------------|-----------|-----------------|
<<<<<<< HEAD
| Робототехника | Пн    | 15:30–17:00 | 208       | Петров А.И.     |
| Шахматы       | Вт    | 15:00–16:00 | 115       | Сидорова Е.В.   |
| Рисование     | Ср    | 16:30–18:00 | 310       | Орлова Н.П.     |
=======
| Робототехника | Пн    | 15:00–16:30 | 204       | Петров А.И.     |
| Шахматы       | Вт    | 14:30–15:30 | 112       | Сидорова Е.В.   |
| Рисование     | Ср    | 16:00–17:30 | 305       | Орлова Н.П.     |
| Программирование | Чт | 15:30–17:00 | 210       | Волк С.         |
| Театр         | Пт    | 14:00–15:30 | Актовый зал | Лебедева М.К. |

Всего кружков: 5.
>>>>>>> feature/add-clubs
```

**В чём суть конфликта:** со стороны `HEAD` (main, куда уже влилась `feature/update-times`) —
**новые** время и аудитории трёх старых кружков; со стороны `feature/add-clubs` — **старые** значения
этих же строк плюс две новые строки и счётчик.

### 8. Как разрешили

Решение осознанное, а не «взять одну сторону»:

* время и аудитории существующих кружков — **из `HEAD`** (актуальные, после `feature/update-times`);
* строки «Программирование», «Театр» и «Всего кружков: 5.» — **из `feature/add-clubs`**;
* маркеры `<<<<<<<`, `=======`, `>>>>>>>` удалены, таблица пере-выровнена (шире колонка «Аудитория»,
  т.к. появилась «Актовый зал»).

Итог:

```text
| Кружок           | День  | Время       | Аудитория   | Руководитель    |
|------------------|-------|-------------|-------------|-----------------|
| Робототехника    | Пн    | 15:30–17:00 | 208         | Петров А.И.     |
| Шахматы          | Вт    | 15:00–16:00 | 115         | Сидорова Е.В.   |
| Рисование        | Ср    | 16:30–18:00 | 310         | Орлова Н.П.     |
| Программирование | Чт    | 15:30–17:00 | 210         | Волк С.         |
| Театр            | Пт    | 14:00–15:30 | Актовый зал | Лебедева М.К.   |

Всего кружков: 5.
```

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' schedule.md   # пусто — маркеров не осталось
git add schedule.md
git commit -m "Merge branch 'feature/add-clubs' into main (resolve schedule conflict: keep new times, add new clubs)"
```

### 9. Push результата

```bash
git push origin main
```

```
   e31cc8f..92177f0  main -> main
```

### 10. Синхронизация: pull чужой правки

Коллега в другом клоне поменял срок записи («до 5 числа» → «до 10 числа») и запушил в `main`.

```bash
git fetch origin
git status -sb          # ## main...origin/main [behind 1]
git pull --no-rebase origin main
```

```
Updating 92177f0..3e18985
Fast-forward
 schedule.md | 2 +-
```

## Итоговая история

```bash
git log --oneline --graph --all
```

```
* 3e18985 Extend enrollment deadline to the 10th
*   92177f0 Merge branch 'feature/add-clubs' into main (resolve schedule conflict: keep new times, add new clubs)
|\
| * eab34f3 Add total clubs counter below the table
| * a5c2f15 Add new clubs: programming (Thu) and theatre (Fri)
* |   320295d Merge branch 'feature/update-times' into main
|\ \
| * | f049019 Update time and rooms of existing clubs (robotics, chess, drawing)
| |/
* / e31cc8f Fix semester label in header
|/
* ed396d8 Add .gitignore
* 8f488e1 Initial commit: schedule of school clubs (table + landing page)
```

## Ссылка на репозиторий

<!-- вставьте URL: https://github.com/<user>/<repo> -->
