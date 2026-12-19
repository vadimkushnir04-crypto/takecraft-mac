**English** · [Русский](#takecraft-для-mac)

# Takecraft for Mac

**Takecraft is a free AI-powered video editor for Mac that lets AI put together the first cut.**

Drop in an interview, podcast or talking-head video. AI selects takes, removes unwanted speech and arranges the footage on an editable timeline.

Adjust cuts manually or describe your changes in natural language. For example, type “Bring back the bear joke” in chat to see which line the model suggests restoring.

Takecraft gives AI editing tools that work directly on your timeline. One command can cut a whole run of retakes, reducing manual work and the number of tokens needed to describe the edit.

In a test, five consecutive takes repeated the same line as the final take. One command cut all five as a range and kept the same final take. That reduced the JSON commands from **105 to 31 tokens** (o200k_base).

This count covers editing commands only. Total cost depends on the footage and the model.

[How the edit works](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=en#tokens)

## Download

### [↓ Download Takecraft for Mac · ZIP](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/Takecraft-Mac-arm64.zip)

**Free · Apple Silicon · macOS 14 or later · Public Beta**

[Official website](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=en) · [Getting started](START_HERE_en.md) · [All releases](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases)

> [!IMPORTANT]
> **First launch on macOS**
>
> Takecraft is currently in public beta and has not yet been notarized by Apple. macOS may display a security warning when you open the application for the first time.
>
> 1. Download Takecraft from the official GitHub release.
> 2. Verify the archive against the published [SHA-256 checksum](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/SHA256SUMS.txt).
> 3. Unzip the archive and move Takecraft.app to Applications.
> 4. Try opening the application. If macOS blocks it, click **Done**.
> 5. Open **System Settings → Privacy & Security**.
> 6. Find the Takecraft warning and click **Open Anyway** if you trust the application.
> 7. Confirm and launch Takecraft.
>
> This is normally a one-time step for the installed build. You do not need to disable macOS security features.
>
> If the checksums differ or you have doubts about the downloaded file, do not open it.
>
> [Apple's official guidance](https://support.apple.com/en-us/102445)

![Takecraft timeline](shot-en-editor.png)

## Features

- AI-powered rough-cut editing.
- Automatic take selection.
- Removal of repeated takes, fillers and unwanted speech.
- Customizable editing rules.
- Editable timeline with manual adjustments.
- Natural language editing through chat.
- Local and external AI model support.
- Automatic transcription.
- Vertical clips for Shorts and Reels.
- Audio and color finishing for MP4 export.
- Premiere Pro XML export.

## Shorts from an episode

AI suggests moments for vertical clips. Preview them in 9:16 and choose what to keep.

![Shorts](shot-en-shorts.png)

## Installation and setup

1. Download the ZIP archive and double-click to unpack it.
2. Drag Takecraft.app to Applications.
3. Launch the application and follow the first-launch instructions above if necessary.
4. Choose **On This Mac** to set up a local model, or connect an assistant of your choice.
5. Import your footage and start editing.

[Detailed setup guide](START_HERE_en.md)

### Language

On first launch, Takecraft uses Russian if macOS is set to Russian and English otherwise.

In the Mac menu bar, open **Language** (Язык), choose **English** or **Русский**, and restart Takecraft.

For English speech, use Whisper for transcription.

## System requirements

- Mac with Apple Silicon.
- macOS 14 or later.
- macOS 26.2 or later for the built-in MLX engine.
- Available disk space for downloaded AI models.
- Internet access for initial model downloads.

Models are downloaded separately.

Local editing works without a paid API key. External assistants require their own access and may charge for use.

## Try your first edit

Record the same idea twice, leaving a short pause. Import the file and try this request:

> Keep the better take. Leave natural pauses and keep the beginning of each word intact.

Listen to the start and end of the phrase. Restore a removed section and try undo.

Export and review a short MP4.

Keep your original files if you want to continue editing with Premiere XML.

## AI models and privacy

Transcription and media processing run on your Mac.

For editorial decisions, choose a local model or an external assistant. An external assistant receives your prompt and transcript, including details about spoken lines. Its pricing and privacy policy apply.

Editing and chat have separate settings. Both support:

- Built-in AI models.
- MCP.
- Custom API.

To use LM Studio as a server, open **Custom API** and pick a model from its list.

Test the connection before starting a long edit. Chat requests to your server require confirmation.

[Choose and connect a model](START_HERE_en.md)

## Feedback and bug reports

Takecraft is currently in public beta. Feedback, feature requests and bug reports are welcome.

If you encounter a problem, please include your macOS version, Mac model, Takecraft version and a description of the issue.

[Report a bug or suggest a feature](https://github.com/vadimkushnir04-crypto/takecraft-mac/issues)

## Terms and components

You may install Takecraft for free and use it for personal and commercial editing.

Takecraft's own code is closed source. You must have the rights to footage, music, fonts and other material you use. Third-party components retain their own license terms.

In Finder, select Takecraft, choose **Show Package Contents**, and open `Contents/Resources`.

- `Fonts` contains font licenses.
- `Engine/Licenses` and the paths in `Engine/vendor-inventory.json` contain library licenses and notices.
- `Engine/tools/ffmpeg` contains separate [FFmpeg](https://ffmpeg.org/) and ffprobe tools licensed under GNU LGPL 2.1 or later. The `sources` subfolder contains the source archive, licenses and build commands. Takecraft's terms do not restrict rights granted by those licenses.

---

[English](#takecraft-for-mac) · **Русский**

# Takecraft для Mac

**Takecraft — бесплатный видеоредактор для Mac, который использует искусственный интеллект для создания чернового монтажа.**

Загрузите интервью, подкаст или разговорное видео. ИИ выберет дубли, удалит ненужные фрагменты речи и соберёт материал на редактируемом таймлайне.

Корректируйте склейки вручную или описывайте изменения обычным языком. Например, напишите в чате «Верни шутку про медведя», чтобы увидеть, какую реплику ИИ предложит восстановить.

Takecraft предоставляет искусственному интеллекту инструменты, работающие непосредственно с таймлайном. Одна команда может удалить целую последовательность повторных дублей, сокращая объём ручной работы и количество токенов, необходимых для описания монтажа.

В одном из тестов пять последовательных дублей повторяли ту же реплику, что и финальный дубль. Одна команда удалила все пять дублей диапазоном, сохранив тот же финальный дубль. Это сократило объём JSON-команд со **105 до 31 токена** (o200k_base).

Расчёт учитывает только монтажные команды. Общая стоимость обработки зависит от исходного материала и выбранной модели.

[Как работает монтаж](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=ru#tokens)

## Скачать

### [↓ Скачать Takecraft для Mac · ZIP](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/Takecraft-Mac-arm64.zip)

**Бесплатно · Apple Silicon · macOS 14 или новее · Публичная бета-версия**

[Официальный сайт](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=ru) · [Руководство по настройке](START_HERE_ru.md) · [Все версии](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases)

> [!IMPORTANT]
> **Первый запуск на macOS**
>
> Takecraft находится в стадии публичного бета-тестирования и пока не прошёл нотариализацию Apple. При первом запуске macOS может показать предупреждение безопасности.
>
> 1. Скачайте Takecraft из официального релиза на GitHub.
> 2. Сверьте контрольную сумму архива с опубликованной [SHA-256](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/SHA256SUMS.txt).
> 3. Распакуйте архив и перенесите Takecraft.app в папку «Программы».
> 4. Попробуйте открыть приложение. Если macOS заблокирует запуск, нажмите «Готово» (Done).
> 5. Откройте **Системные настройки → Конфиденциальность и безопасность**.
> 6. Найдите предупреждение о Takecraft и нажмите **«Всё равно открыть» (Open Anyway)**, если доверяете приложению.
> 7. Подтвердите запуск.
>
> Обычно эту процедуру необходимо выполнить только один раз для установленной сборки. Отключать системные функции безопасности macOS не требуется.
>
> Если контрольные суммы не совпадают или у вас есть сомнения в происхождении файла, не открывайте приложение.
>
> [Официальная инструкция Apple](https://support.apple.com/ru-ru/102445)

![Таймлайн Takecraft](shot-ru-editor.png)

## Возможности

- Черновой монтаж с помощью искусственного интеллекта.
- Автоматический выбор дублей.
- Удаление повторов, слов-паразитов и ненужных фрагментов речи.
- Настраиваемые правила монтажа.
- Редактируемый таймлайн с ручной корректировкой.
- Управление монтажом через чат обычным языком.
- Поддержка локальных и внешних ИИ-моделей.
- Автоматическое распознавание речи.
- Создание вертикальных роликов для Shorts и Reels.
- Обработка звука и цвета при экспорте MP4.
- Экспорт XML для Adobe Premiere Pro.

## Shorts и Reels из длинных видео

ИИ предлагает фрагменты для вертикальных роликов. Просматривайте их в формате 9:16 и выбирайте подходящие.

![Вертикальные ролики](shot-ru-shorts.png)

## Установка и настройка

1. Скачайте ZIP-архив и распакуйте его.
2. Перенесите Takecraft.app в папку «Программы».
3. Запустите приложение и при необходимости выполните инструкцию первого запуска, указанную выше.
4. Выберите локальную модель или подключите внешний ИИ-ассистент.
5. Загрузите исходный материал и начните монтаж.

[Подробное руководство по настройке](START_HERE_ru.md)

### Язык приложения

При первом запуске Takecraft использует русский язык, если macOS настроена на русский, и английский в остальных случаях.

Для смены языка откройте меню **Language / Язык** в верхней строке меню macOS, выберите нужный язык и перезапустите Takecraft.

Для распознавания английской речи используйте Whisper.

## Системные требования

- Mac с процессором Apple Silicon.
- macOS 14 или новее.
- macOS 26.2 или новее для встроенного движка MLX.
- Свободное место на диске для загрузки ИИ-моделей.
- Интернет для первоначальной загрузки моделей.

Модели загружаются отдельно.

Локальный монтаж не требует платного API-ключа. Внешние ИИ-сервисы могут требовать отдельного доступа и оплаты.

## Попробуйте первый монтаж

Запишите одну и ту же мысль дважды, оставив небольшую паузу между дублями. Загрузите файл и попробуйте следующий запрос:

> Оставь лучший дубль. Сохрани естественные паузы и не обрезай начало слов.

Прослушайте начало и конец фразы. Попробуйте восстановить удалённый фрагмент и отменить изменение.

Экспортируйте короткое MP4-видео и проверьте результат.

Сохраняйте оригинальные исходники, если планируете продолжить монтаж через XML в Premiere Pro.

## ИИ-модели и конфиденциальность

Распознавание речи и обработка медиаданных выполняются на вашем Mac.

Для принятия монтажных решений можно использовать локальную модель или внешний ИИ-ассистент.

При использовании внешнего ассистента ему передаются ваш запрос и расшифровка речи, включая информацию о произнесённых репликах. Применяются условия оплаты и политика конфиденциальности выбранного сервиса.

Монтаж и чат имеют отдельные настройки. Оба поддерживают:

- Встроенные ИИ-модели.
- MCP.
- Custom API.

Для использования LM Studio в качестве сервера откройте **Custom API** и выберите модель из списка.

Проверьте подключение перед началом продолжительного монтажа. Запросы чата к вашему серверу требуют подтверждения.

[Выбор и подключение модели](START_HERE_ru.md)

## Обратная связь и сообщения об ошибках

Takecraft находится в стадии публичного бета-тестирования. Буду рад вашим отзывам, предложениям по развитию приложения и сообщениям об ошибках.

Если вы столкнулись с проблемой, укажите версию macOS, модель Mac, версию Takecraft и описание проблемы.

[Сообщить об ошибке или предложить функцию](https://github.com/vadimkushnir04-crypto/takecraft-mac/issues)

## Условия использования и компоненты

Takecraft можно бесплатно устанавливать и использовать для личного и коммерческого видеомонтажа.

Собственный исходный код Takecraft закрыт. Пользователь должен обладать необходимыми правами на используемые видео, музыку, шрифты и другие материалы. Сторонние компоненты распространяются на условиях собственных лицензий.

В Finder выберите Takecraft, нажмите **«Показать содержимое пакета»** и откройте `Contents/Resources`.

- `Fonts` содержит лицензии шрифтов.
- `Engine/Licenses` и пути, указанные в `Engine/vendor-inventory.json`, содержат лицензии библиотек и уведомления.
- `Engine/tools/ffmpeg` содержит отдельные инструменты [FFmpeg](https://ffmpeg.org/) и ffprobe, распространяемые по лицензии GNU LGPL 2.1 или более поздней версии. Подпапка `sources` содержит архив исходного кода, лицензии и команды сборки. Условия использования Takecraft не ограничивают права, предоставляемые этими лицензиями.
