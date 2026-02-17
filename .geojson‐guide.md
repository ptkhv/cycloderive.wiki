Welcome to the cycloderive wiki!
# Руководство по использованию Overpass API

**Overpass API** — это интерфейс для чтения данных из OpenStreetMap, позволяющий выполнять сложные запросы по тегам, типам объектов и географическим областям. Данное руководство описывает основные принципы работы с API, примеры запросов и справочную информацию по тегам.

## Содержание
- [Где тестировать запросы](#где-тестировать-запросы)
- [Базовый синтаксис](#базовый-синтаксис)
- [Примеры запросов](#примеры-запросов)
- [Словарь тегов OSM](#словарь-тегов-osm)
- [Сохранение результатов](#сохранение-результатов)
- [Советы и рекомендации](#советы-и-рекомендации)
- [Полезные ресурсы](#полезные-ресурсы)

---

## Где тестировать запросы

### Overpass Turbo
Наиболее удобный инструмент для разработки и отладки запросов — **[Overpass Turbo](https://overpass-turbo.eu/)**. Он предоставляет:
- интерактивную карту для выбора области;
- редактор запросов с подсветкой синтаксиса;
- визуализацию результатов непосредственно на карте;
- возможность экспорта данных в форматы GeoJSON, GPX и другие.

### Прямой вызов API
Запросы можно отправлять напрямую к публичным экземплярам Overpass API, например:
```bash
curl -X POST -d @query.txt https://overpass-api.de/api/interpreter -O output.json
```

---

## Базовый синтаксис

Типичный запрос имеет следующую структуру:

```overpassql
[out:json][timeout:25];
(
  // здесь перечисляются искомые объекты
);
out body;
>;
out skel qt;
```

**Пояснения:**
- `[out:json]` — задаёт формат выходных данных (JSON, XML или CSV).
- `[timeout:25]` — максимальное время выполнения запроса в секундах (можно увеличить для больших областей).
- `(` `)` — блок, в котором перечисляются критерии отбора объектов.
- `out body;` — выводит полную информацию об объектах (включая теги).
- `>` — рекурсивно получает все узлы, составляющие линии и отношения.
- `out skel qt;` — выводит геометрию объектов в сжатом виде (быстрее).

Объекты могут быть трёх основных типов: **node** (точка), **way** (линия), **relation** (отношение).

---

## Примеры запросов

### 1. Простой запрос: один тип объектов
Получить все велосипедные дорожки в заданном прямоугольнике (юг, запад, север, восток):

```overpassql
[out:json][timeout:25];
(
  way["highway"="cycleway"](55.5,37.3,56.0,38.0);
);
out body;
>;
out skel qt;
```

### 2. Два типа объектов
Получить велосипедные дорожки и пешеходные тропы:

```overpassql
[out:json][timeout:25];
(
  way["highway"="cycleway"](55.5,37.3,56.0,38.0);
  way["highway"="path"](55.5,37.3,56.0,38.0);
);
out body;
>;
out skel qt;
```

### 3. Запрос с исключением
Получить велосипедные дорожки и пешеходные тропы, но исключить тропы с грунтовым покрытием (`surface=ground`):

```overpassql
[out:json][timeout:25];
(
  way["highway"="cycleway"](55.5,37.3,56.0,38.0);
  way["highway"="path"]["surface"!="ground"](55.5,37.3,56.0,38.0);
);
out body;
>;
out skel qt;
```

### 4. Запрос с OR-условием
Получить дороги типа `secondary` или `tertiary`:

```overpassql
[out:json][timeout:25];
(
  way["highway"~"secondary|tertiary"](55.5,37.3,56.0,38.0);
);
out body;
>;
out skel qt;
```

### 5. Разные типы объектов в одном запросе
Получить железнодорожные станции (точки) и основные дороги (линии):

```overpassql
[out:json][timeout:25];
(
  node["railway"="station"](55.5,37.3,56.0,38.0);
  way["highway"~"primary|secondary"](55.5,37.3,56.0,38.0);
);
out body;
>;
out skel qt;
```

---

## Словарь тегов OSM

Ниже приведены основные теги, используемые для классификации объектов в OpenStreetMap. Более подробную информацию можно найти на [OpenStreetMap Wiki](https://wiki.openstreetmap.org/).

### Дороги (highway)

| Тег | Описание | Рекомендация для велосипеда |
|------|----------|:----------------------------:|
| `highway=motorway` | Автомагистраль | нет |
| `highway=trunk` | Магистральная дорога | нет |
| `highway=primary` | Основная дорога федерального значения | осторожно |
| `highway=secondary` | Второстепенная дорога регионального значения | да |
| `highway=tertiary` | Третичная дорога местного значения | да |
| `highway=unclassified` | Неклассифицированная дорога | да |
| `highway=residential` | Жилая улица | да |
| `highway=living_street` | Жилая зона (приоритет пешеходов) | да |
| `highway=service` | Служебная дорога (подъезды, парковки) | да |
| `highway=track` | Грунтовая / полевая дорога | да |
| `highway=cycleway` | Выделенная велосипедная дорожка | да |
| `highway=path` | Пешеходная / велосипедная тропа | да |
| `highway=footway` | Пешеходная дорожка | да |
| `highway=pedestrian` | Пешеходная зона | да |
| `highway=steps` | Лестницы | нет |
| `highway=bridleway` | Конная тропа | да |

### Железные дороги (railway)

| Тег | Описание |
|------|----------|
| `railway=rail` | Железнодорожные пути |
| `railway=station` | Железнодорожная станция (здание и платформы) |
| `railway=halt` | Остановочный пункт |
| `railway=platform` | Платформа |
| `railway=subway` | Метро |
| `railway=tram` | Трамвайные пути |
| `railway=light_rail` | Легкорельсовый транспорт |
| `railway=disused` | Неиспользуемые пути |
| `railway=abandoned` | Заброшенные пути |
| `railway=narrow_gauge` | Узкоколейная железная дорога |

### Водные объекты (water)

| Тег | Описание |
|------|----------|
| `waterway=river` | Река (линия) |
| `waterway=stream` | Ручей |
| `waterway=canal` | Канал |
| `waterway=drain` | Дренажная канава |
| `waterway=riverbank` | Берег реки (полигон) |
| `natural=water` | Водоём (озеро, пруд) |
| `water=lake` | Озеро |
| `water=pond` | Пруд |
| `water=reservoir` | Водохранилище |
| `natural=wetland` | Болото |

### Природные объекты (natural)

| Тег | Описание |
|------|----------|
| `natural=water` | Вода (озёра, пруды) |
| `natural=wood` | Лес |
| `natural=forest` | Лес (управляемый) |
| `natural=grassland` | Луг |
| `natural=heath` | Пустошь |
| `natural=scrub` | Кустарник |
| `natural=sand` | Песок |
| `natural=beach` | Пляж |
| `natural=cliff` | Обрыв |
| `natural=peak` | Вершина |
| `natural=hill` | Холм |

### Административные границы (boundary)

| Тег | Описание |
|------|----------|
| `boundary=administrative` | Административная граница |
| `admin_level=2` | Государственная граница |
| `admin_level=4` | Регион / область |
| `admin_level=6` | Район |
| `admin_level=8` | Город / поселение |
| `boundary=national_park` | Национальный парк |
| `boundary=protected_area` | Охраняемая природная территория |

---

## Сохранение результатов

### В Overpass Turbo
1. Выполните запрос.
2. Нажмите кнопку **«Экспорт»**.
3. Выберите формат **GeoJSON** (или другой) и сохраните файл.

### С помощью Python
```python
import requests
import json

query = """
[out:json][timeout:60];
(
  way["highway"="cycleway"](60.1,28.0,62.0,32.0);
);
out body;
>;
out skel qt;
"""

response = requests.post(
    'http://overpass-api.de/api/interpreter',
    data={'data': query}
)

data = response.json()
with open('cycleways.geojson', 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
```

### Через командную строку (curl)
```bash
curl -X POST -d @query.txt https://overpass-api.de/api/interpreter -O output.geojson
```
где `query.txt` содержит текст запроса.

---

## Советы и рекомендации

| Рекомендация | Описание |
|---------------|----------|
| **Начинайте с малого** | Сначала ограничьтесь небольшой областью для проверки корректности запроса. |
| **Увеличивайте таймаут** | Для больших регионов установите `[timeout:90]` или выше. |
| **Комбинируйте типы** | Можно запрашивать одновременно узлы, линии и отношения. |
| **Используйте визуализацию** | Overpass Turbo помогает сразу увидеть, какие объекты попадают в выборку. |
| **Сохраняйте запросы** | Полезно для повторного использования и документирования. |

---

## Полезные ресурсы

- [Overpass Turbo](https://overpass-turbo.eu/) — онлайн-редактор запросов с картой.
- [OSM Wiki: Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) — подробная документация.
- [Overpass API Language Guide](https://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide) — руководство по языку запросов.
- [Taginfo](https://taginfo.openstreetmap.org/) — статистика использования тегов.
- [OSM Tag Finder](https://tagfinder.herokuapp.com/) — поиск тегов по ключевым словам.