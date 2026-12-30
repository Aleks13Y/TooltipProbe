# RU TooltipProbe
DAZ Studio 6.26 plugin that enhances Content Library tooltips with enlarged thumbnail previews using Lanczos 3 resampling.

TooltipProbe — Увеличенные подсказки Content Library для DAZ Studio
TooltipProbe — плагин для DAZ Studio, который увеличивает изображения миниатюр в Content Library при наведении курсора мыши.

Плагин увеличивает исходную миниатюру примерно с 91×91 до 273×273 пикселей, позволяя лучше рассмотреть содержимое, не открывая его.

Основные возможности:
- Увеличение миниатюр в 3 раза.
- Масштабирование с использованием фильтра Lanczos 3.
- Сохранение текстовой информации стандартной подсказки DAZ Studio.
- Отсутствие изменений исходных PNG, .tip.png и других файлов.
- Отображение увеличенного изображения в отдельном overlay-окне.
- Обновление изображения и текста при переходе к другой миниатюре.
- Уменьшение мерцания при движении мыши.
Как работает:

Плагин отслеживает окна подсказок Content Library. Когда появляется подсказка миниатюры, он извлекает её HTML-содержимое, находит изображение и создаёт увеличенную копию с помощью Lanczos 3.

Увеличенное изображение показывается в отдельном окне поверх интерфейса. Исходная подсказка остаётся активной, но невидимой, поэтому DAZ Studio может продолжать обновлять её содержимое.

Вся обработка изображений происходит в оперативной памяти. Исходные файлы на диске не изменяются.


# EN TooltipProbe — Enhanced Content Library Tooltips for DAZ Studio

**TooltipProbe** is a DAZ Studio plugin that enhances thumbnail previews in the Content Library by displaying enlarged images when hovering over items.

The plugin enlarges the original thumbnail from approximately **91×91 to 273×273 pixels**, making it easier to inspect content without opening it.

## Features

- **Enlarged previews** — displays thumbnail images at 3× their original size.
- **Lanczos 3 resampling** — uses Lanczos filtering to improve image scaling quality.
- **Original tooltip text preserved** — keeps the text information from the standard DAZ Studio tooltip.
- **No source file modification** — does not modify, overwrite, or replace the original thumbnail images or tooltip files.
- **Overlay-based display** — uses a separate overlay window while keeping the original tooltip active in the background.
- **Smooth thumbnail switching** — updates the preview when moving between different Content Library items.
- **Reduced flickering** — avoids repeatedly modifying the original tooltip during mouse movement.

## How It Works

TooltipProbe monitors tooltip windows used by the DAZ Studio Content Library.

When a thumbnail tooltip appears, the plugin extracts its HTML content, locates the thumbnail image, and creates an enlarged version using Lanczos 3 resampling.

The enlarged preview is displayed in a separate overlay window. The original tooltip remains active but invisible, allowing DAZ Studio to continue updating its content normally.

All image processing is performed in memory. Original files on disk remain untouched.

## Compatibility

- DAZ Studio 6
- Windows
