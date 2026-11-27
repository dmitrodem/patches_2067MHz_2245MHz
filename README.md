# S-band patch antenna

Проект печатной антенной структуры S-диапазона: две patch-антенны на плате KiCad, согласование через делитель Mini-Circuits QCC-22+ и электромагнитная модель размещения в Ansys HFSS.

![Общий вид проекта](img/overview.png)

## Что находится в репозитории

| Каталог | Содержимое |
| --- | --- |
| `kicad/` | Схема, разводка платы, проект, символы и локальные footprint'ы KiCad |
| `hfss/` | База 3D Layout HFSS `placement.aedb` |
| `touchstone/` | S-параметры модели и вспомогательная модель делителя |
| `img/` | Иллюстрации проекта и графики результатов |
| `rezonit_stackup.xml` | Описание стека слоёв и материалов для Ansys |

Основные файлы:

- [`kicad/s_band_patch.kicad_sch`](kicad/s_band_patch.kicad_sch) — электрическая схема;
- [`kicad/s_band_patch.kicad_pcb`](kicad/s_band_patch.kicad_pcb) — плата и геометрия печатных проводников;
- [`kicad/s_band_patch.kicad_pro`](kicad/s_band_patch.kicad_pro) — проект KiCad;
- [`hfss/placement.aedb`](hfss/placement.aedb) — HFSS-модель размещения антенн;
- [`rezonit_stackup.xml`](rezonit_stackup.xml) — исходное описание стека слоёв;
- [`touchstone/placement.s4p`](touchstone/placement.s4p) — 4-портовые S-параметры из HFSS;
- [`touchstone/QCC-22+___Plus25degC.S3P`](touchstone/QCC-22+___Plus25degC.S3P) — 3-портовая модель делителя QCC-22+ при +25 °C;
- [`img/s_param.png`](img/s_param.png) — график S-параметров.

## Параметры HFSS-экспорта

В комментариях файла `placement.s4p` указаны параметры варианта:

- положение точки питания `feed_pos = 7 mm`;
- размер patch `patch_a = 35 mm`;
- расстояние между patch-элементами `patch_sep = 55 mm`;
- опорное сопротивление портов — 50 Ом;
- формат данных — magnitude/angle (`MA`), частота — GHz.

Экспорт выполнен из HFSS 3D Layout 2024.1.0. Файл содержит данные для четырёх портов; фактический диапазон частот и шаг следует считывать из заголовка/строк данных Touchstone при последующей обработке.

## Стек слоёв

Стек приведён непосредственно из [`rezonit_stackup.xml`](rezonit_stackup.xml). Единицы толщины в XML — `µm`; порядок указан сверху вниз.

[`img/hfss_stackup.png`](img/hfss_stackup.png)

| Порядок | Слой | Тип | Материал | Толщина |
| ---: | --- | --- | --- | ---: |
| 1 | `top` | conductor | copper | 18 µm |
| 2 | `substrate1` | dielectric | ro4003 | 1524 µm |
| 3 | `prepreg1` | dielectric | ro4450f | 102 µm |
| 4 | `substrate2` | dielectric | ro4003 | 1524 µm |
| 5 | `prepreg2` | dielectric | ro4450f | 102 µm |
| 6 | `l1` | слой проводника | copper | 18 µm |
| 7 | `substrate3` | dielectric | ro4003 | 508 µm |
| 8 | `bottom` | conductor | copper | 18 µm |
| 9 | `res_film` | conductor | copper | 0 µm |

Служебные слои `Outline`, `Assembly Top` и `Silkscreen Top` также определены в XML, но не имеют толщины и не являются частью электрического сечения.

Параметры диэлектриков из файла:

- `ro4003`: относительная диэлектрическая проницаемость `εr = 3.55`, тангенс угла диэлектрических потерь `tanδ = 0.0027`;
- `ro4450f`: `εr = 3.52`, `tanδ = 0.002`.

Для меди `copper` задана проводимость `58 000 000 S/m`. При импорте стека используйте именно XML как источник параметров HFSS.

## Открытие проекта

### KiCad

Откройте `kicad/s_band_patch.kicad_pro` в KiCad 10.x или совместимой версии. Для просмотра платы можно открыть `kicad/s_band_patch.kicad_pcb` напрямую.

### HFSS

Откройте каталог `hfss/placement.aedb` из Ansys Electronics Desktop с поддержкой HFSS 3D Layout. Не переименовывайте и не перемещайте отдельные файлы внутри каталога базы данных.

### Обработка S-параметров

`touchstone/placement.s4p` можно импортировать в scikit-rf, Keysight PathWave или другой совместимый инструмент. При импорте учитывайте, что частоты заданы в GHz, а S-параметры — в формате magnitude/angle при 50 Ом.

Пример для Python/scikit-rf:

```python
import skrf as rf

network = rf.Network("touchstone/placement.s4p")
print(network.frequency)
network.plot_s_db()
```

## Иллюстрации

Общий вид и график S-параметров находятся в каталоге [`img/`](img/). Изображения являются производными материалами и не заменяют исходные KiCad/HFSS-файлы.

## Примечания

- Файлы Touchstone содержат результаты моделирования/экспорта, а не сценарий автоматического запуска HFSS.
- Перед изготовлением платы проверьте стек материалов, правила производства, размеры переходов и согласование с конкретным экземпляром делителя.
- Результаты моделирования требуют верификации измерением изготовленного образца.
