# 🌀 limb0: Искажатель картинок / Image Distorter

[Русский](#русский) · [English](#english)

**Demo / Демо:** https://dtvminecraaft.github.io/limb0/  
**Repo / Репозиторий:** https://github.com/Dtvminecraaft/limb0

---

## Русский

Одностраничный инструмент, который искажает загруженную картинку так, как это делают нейросети с «плывущими» буквами и фигурами: зеркальные и склеенные символы, раздутые формы, сдвинутые цвета, размазанные дугой детали.

Всё работает прямо в браузере: картинка никуда не отправляется. Страница адаптирована под телефон и переключается между русским и английским (кнопки RU / EN).

### Как пользоваться

1. Нажмите **«Загрузить картинку»** (или **«Пример»**, чтобы попробовать на готовой табличке).
2. Включите нужные искажатели тумблерами.
3. Двигайте ползунки, пока результат не понравится.
4. Нажмите **«Скачать картинку»**, чтобы получить PNG.

Если кнопки скачивания нет, нажмите на картинку правой кнопкой мыши (на телефоне: долгое нажатие) и сохраните её.

### Искажатели (тумблеры)

Тумблеры независимы. Включённые искажатели применяются по цепочке: **буквы → плавное → морф → пикселизация**, и каждый следующий работает с результатом предыдущего. «Искажение цвета» накладывается в самом конце. Если выключить все, показывается оригинал.

| Тумблер | Что делает | Подходит для |
|---|---|---|
| **Нейро-буквы** | Находит тёмные элементы (буквы, знаки) и портит каждый отдельно: зеркалит, переворачивает, растягивает, подменяет другой буквой, обрезает, двоит. Края остаются чёткими. | Знаки, надписи, схемы |
| **Плавное искажение** | Плавная деформация полем смещения с локальными завихрениями; буквы и линии «плывут» и сливаются. | Любые изображения |
| **Морф фигур** | Сдвигает палитру цветов, раздувает фигуры, вставляет жёсткие прямоугольные сдвиги со ступеньками, размазывает детали дугой, смещает содержимое с растянутыми краями. | Флаги, логотипы, плоская графика |
| **Пикселизация** | Превращает результат в крупные квадраты одного цвета (мозаика). Размер квадратов задаёт ползунок «Размер пикселей». | Любые изображения, ретро-вид |

### Ползунки

| Ползунок | Действие |
|---|---|
| **Сила искажения** | Общая сила всех включённых искажателей (0 % = оригинал). |
| **Размер волн / сдвигов** | Масштаб деформаций: для букв это размер сдвигов, для плавного и морфа размер волн и пятен. |
| **Двоение / дуговой смаз** | Нейро-буквы: доля букв с дублем. Плавное: наложение второй версии искажения. Морф: число дуговых размазов. |
| **Зерно** | Меняет рисунок искажения. Одно и то же зерно даёт один и тот же результат. |
| **Порог текста** | Какие тёмные пиксели считать буквами (режим «Нейро-буквы»). Подвигайте, если буквы находятся плохо. |
| **Сдвиг цветов** | Насколько сильно меняется палитра (режим «Морф фигур»). |
| **Размер пикселей** | Размер квадратов мозаики в пикселях (режим «Пикселизация»). |
| **Искажение цвета** | Работает поверх любого результата, даже если все тумблеры выключены: поворачивает оттенок, меняет насыщенность и яркость каналов, смещает красный и синий каналы (цветная «кайма»). 0 % = цвета как есть. |

Кнопки: **«Случайное зерно»**, **«Анимация 0 → 100 %»** (плавно растит силу), **«Пример»**.

### Советы

- Для крупных фигур (флаги, логотипы) попробуйте силу 50–70 % и размер волн 60–100.
- Для надписей включите «Нейро-буквы» и подберите порог текста.
- Чтобы получить другой вариант, нажмите «Случайное зерно».

### Ограничения

- Картинки уменьшаются до 800 px по ширине (на узких экранах до 560 px), чтобы расчёт шёл быстро.
- Расчёт попиксельный, поэтому на больших картинках и слабых телефонах ползунки могут слегка подтормаживать.
- Результат случайный и лишь имитирует вид нейросетевых артефактов, настоящей нейросети внутри нет.

### Как устроено

Один HTML-файл без зависимостей: Canvas 2D, чистый JavaScript.

- **Нейро-буквы:** поиск связных тёмных областей, вырезка каждой с мягкими краями, затем отдельные преобразования (зеркало, поворот, масштаб, подмена, обрезка, дубль).
- **Плавное искажение:** value-noise в несколько октав плюс локальные вихри, билинейная выборка.
- **Морф фигур:** k-means по палитре (5 цветов) для сдвига цветов; раздутия и сдвиги по областям; ступеньки через квантование координат; дуговой смаз выбором «самого непохожего на фон» пикселя вдоль дуги.
- Случайность задаётся генератором с зерном, поэтому результат воспроизводим.

### Авторы

**DimonTV33**. Страница создана вместе с Claude (Anthropic).

---

## English

A single-page tool that distorts an image the way early AI image models do: mirrored and fused letters, bloated shapes, shifted colors and details smeared along an arc.

Everything runs in your browser, and your picture is never uploaded. The page is mobile-friendly and switches between Russian and English (RU / EN buttons).

### Usage

1. Press **Upload image** (or **Sample** to try the built-in sign).
2. Turn on the distorters you want with the toggles.
3. Adjust the sliders until you like the result.
4. Press **Download image** to get a PNG.

If the download button is missing, right-click the image (on a phone: long-press it) and save it.

### Distorters (toggles)

The toggles are independent. Enabled distorters run as a chain: **letters → smooth → morph → pixelation**, each one working on the previous result. Color distortion is applied last. With all of them off, you see the original.

| Toggle | What it does | Good for |
|---|---|---|
| **Neural letters** | Finds dark elements (letters, symbols) and mangles each one separately: mirror, flip, stretch, swap with another glyph, truncate, duplicate. Edges stay crisp. | Signs, captions, diagrams |
| **Smooth warp** | Smooth displacement-field deformation with local swirls; letters and lines flow and merge. | Any image |
| **Shape morph** | Shifts the color palette, bloats shapes, inserts hard rectangular shifts with stair-step edges, smears details along an arc, offsets content with stretched edges. | Flags, logos, flat graphics |
| **Pixelation** | Turns the result into large single-color squares (mosaic). The square size is set by the Pixel size slider. | Any image, retro look |

### Sliders

| Slider | Effect |
|---|---|
| **Distortion strength** | Overall strength of all enabled distorters (0% = original). |
| **Wave / shift size** | Scale of the deformations: shift size for letters, wave and blob size for warp and morph. |
| **Ghosting / arc smear** | Letters: share of glyphs that get a duplicate. Warp: overlays a second distorted copy. Morph: number of arc smears. |
| **Seed** | Changes the distortion pattern. The same seed always gives the same result. |
| **Text threshold** | Which dark pixels count as letters (Neural letters). Adjust it if letters are not detected well. |
| **Color shift** | How strongly the palette changes (Shape morph). |
| **Pixel size** | Size of the mosaic squares in pixels (Pixelation). |
| **Color distortion** | Works on top of any result, even with all toggles off: rotates the hue, changes saturation and per-channel brightness, and offsets the red and blue channels (color fringing). 0% = colors untouched. |

Buttons: **Random seed**, **Animate 0 → 100%** (smoothly raises the strength), **Sample**.

### Tips

- For large shapes (flags, logos) try strength 50–70% and wave size 60–100.
- For text, enable Neural letters and tune the text threshold.
- Press Random seed for a different variation.

### Limitations

- Images are downscaled to 800 px wide (560 px on narrow screens) to keep rendering fast.
- Processing is per-pixel, so large images on weak phones may make the sliders a little laggy.
- The result is random and only imitates the look of AI artifacts: there is no real neural network inside.

### How it works

One dependency-free HTML file: Canvas 2D and plain JavaScript.

- **Neural letters:** connected-component search over dark pixels, a soft-edged cutout of each one, then per-element transforms (mirror, rotate, scale, swap, truncate, duplicate).
- **Smooth warp:** multi-octave value noise plus local swirls, with bilinear sampling.
- **Shape morph:** k-means over a 5-color palette for the color shift; region-based bulges and shifts; stair-steps by coordinate quantization; arc smear by picking the pixel least like the background along an arc.
- Randomness comes from a seeded generator, so results are reproducible.

### Credits

**DimonTV33**. Built together with Claude (Anthropic).
