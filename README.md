<!--ФОРЖ:МУЗА:НАЧАЛО-->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta@main/repo-muse.svg" width="100%" alt="Муза meta: мастерская КУЗНЯ ПОЛИМАТ, кузня ПОЛИМАТ, раунд 12 · REVE=РЕВО" />
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta@main/forge-divider.svg" width="62%" alt="делитель мастерской КУЗНЯ ПОЛИМАТ" />
</div>
<!--ФОРЖ:МУЗА:КОНЕЦ-->

<!--ФОРЖ:ПАСПОРТ:НАЧАЛО-->
<div align="center">
  <img src="revo-page.svg" width="100%" alt="РЕВО-паспорт страницы meta в каноне ORNAMENTAL MYTHO-REALISM: орнаментальная решётка, медальон-миф, строение файлов, лексикон — по фактическому контенту" />
</div>

| ФАЙЛОВ | ПАПОК | КОММИТОВ | ОБНОВЛЕНО | РЕЛИЗОВ |
|---:|---:|---:|---|---:|
| 37 | 7 | 149 | 2026-12-07 | 1 |
<!--ФОРЖ:ПАСПОРТ:КОНЕЦ-->

# meta

<div align="center">

<a href="https://github.com/rtynbirf/meta"><img src="banner.png" width="100%" alt="meta — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# meta

<div align="center">

<a href="https://github.com/rtynbirf/meta"><img src="banner.png" width="100%" alt="meta — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# meta

<p align="center"><img src="https://cdn.jsdelivr.net/gh/rtynbirf/meta@main/.github/social-preview.png" alt="meta" width="100%"></p>

<div align="center">

<a href="https://github.com/rtynbirf/meta"><img src="banner.png" width="100%" alt="meta — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>



# meta · МЕТА-КАРТА вселенной rtynbirf

> 1 смысл = 1 репо: карта публичного слоя дома, которую считает машина и
> стережёт CI. Репо рождено из `meta-layer-kit` (bootstrap-путь кита) —
> первый боевой деплой комплекта мета-управления.

## Заявление — артефакт — верификатор (E-GATE)

| Элемент | Факт |
|---|---|
| Заявление | Карта собрана инструментами кита из публичного API и стоит под drift-гейтом |
| Артефакт | `MAP.md` + `map.json` — сборка 2026-11-25T20:27:04+00:00: 83 публичных репо, 7 языков, 83 пуша за 30 дней |
| Верификатор | CI `meta-drift`: расхождение карты с живым API = красный; бот `meta-map` пересобирает карту на push и в 04:00 UTC |
| Статус зрелости | первый деплой кита в бою: **проверено** (drift=0 на сборке; дрейф дома 80→83 репо пойман китом до рождения репо) |

## Файлы

| Файл | Что это |
|---|---|
| `MAP.md` | карта: итоговые счётчики (маркеры `<!--c:…-->`) + таблица всех публичных репо |
| `map.json` | та же карта машинным языком |
| `api-capture.json` | офлайн-захват живого API для реплея без сети |
| `meta_snapshot.py` | генератор: `snapshot` / `drift` / `status`, только stdlib |
| `.github/workflows/meta-drift.yml` | CI-страж: карта обязана совпадать с живым API |
| `.github/workflows/meta-map.yml` | бот: пересборка карты на main и ночью |

## Правило №1: руками счётчик — ЗАПРЕЩЁН

Числа живут только маркерами `<!--c:имя-->N<!--/c-->`. Вписывает их `snapshot`,
проверяет `drift` (расхождение = exit 1 = красный CI).

## Команды

```bash
python3 meta_snapshot.py snapshot --login rtynbirf --root .
python3 meta_snapshot.py drift    --login rtynbirf --root .
python3 meta_snapshot.py status   --root .
```

Правила работы в этом репо — `AGENTS.md` (мембрана дома); уязвимости — `SECURITY.md`; лицензия — `LICENSE`.

<!--ФОРЖ:ПОДВАЛ-->
