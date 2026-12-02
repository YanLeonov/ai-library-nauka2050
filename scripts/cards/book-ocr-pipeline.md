# Пайплайн оцифровки старых книг (OCR)

**Назначение:** скриншоты страниц дореволюционной книги → распознавание Tesseract → один общий текст `all_book_text.txt`. Побуквенная («дипломатическая») транскрипция: сохранять «ѣ», «і», «ъ», «ѳ», не давать словарям заменять старые буквы на современные.

## Состав (3 скрипта)

| Скрипт | Что делал |
|---|---|
| `GetScreens.py` (в чате также `CopyAdobe.py`) | Снимок окна Adobe Reader, обрезка серых полей, сохранение страниц как `001.png`, `002.png`, `032.png`… |
| `ocr_script.py` / `transcribe.py` | OCR всех PNG из папки, запись в общий txt |
| `BooksTr.py` | Playwright: вставка двух текстовых инструкций в открытый веб-чат ИИ (поле «Задайте вопрос») |

## Библиотеки

`pip install pillow pytesseract pygetwindow pyautogui` · Playwright — `pip install playwright` + `playwright install chromium` · Tesseract OCR для Windows ставится отдельно.

## Дорогие подводные камни

1. **Путь к Tesseract задавать явно:**
   `pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"`
2. **Ошибка `Error opening data file C:\TransKrib/rus.traineddata`** — Tesseract ищет модель в папке запуска и отбрасывает `tessdata`. Лечится параметром:
   `--tessdata-dir "C:\PROGRA~1\Tesseract-OCR\tessdata"` (короткое имя DOS обходит пробел в `Program Files`). Очистка `TESSDATA_PREFIX` не помогает.
3. **Языковая модель:** `rus_old.traineddata` весит около **14,8 МБ**. Файл на 579 КБ — это HTML-заглушка вместо модели (частая ошибка при скачивании с GitHub через curl).
4. **Отключение словарей** (иначе старые буквы «исправляются»):
   `--psm 6 -c load_system_dawg=0 -c load_freq_dawg=0 -c load_punc_dawg=0 -c load_number_dawg=0`, язык `rus_old+lat`.
5. **Playwright к уже открытому Chrome:** нужен запуск Chrome с `--remote-debugging-port=9222`, затем `p.chromium.connect_over_cdp("http://localhost:9222")`.
6. Вставка текста в чат: буфер обмена через `tkinter` + `Control+V`, отправка `Enter`. Задержка 1 секунда нужна **между** двумя инструкциями, не после вставки.
7. CMD плохо читает кириллицу в путях — `.bat`-ярлыки с русскими именами папок ломаются.

## Статус

- **Код утерян.** На этом ПК от 2026-12-02 нет `C:\TransKrib` и `F:\LibraryBooks\NewProject`. Диск `F:` относится **к другой машине**, не к рабочему ПК — доступ появится позже.
- В экспортированных чатах код сохранился **без отступов** — восстановить копированием нельзя, только переписать по этой карточке.

## Источники (для деталей)

- `ChatAIYanLeonov_chat_2026-08-15T01-35-05 кодинг транскрибирования.txt`
- `ChatAIYanLeonov_chat_2026-08-15T02-40-24 какой то кодинг.txt`
- `ChatAIYanLeonov_chat_2026-08-15T02-54-17. какой то транскриб кодингtxt.txt`
