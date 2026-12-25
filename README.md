# Telegram Form Generator / Генератор анкет

[English](#english) · [Русский](#русский) · [Windows release v1.0](https://github.com/ProstoDaniil/telegram-form-generator/releases/tag/v1.0) · [MIT](LICENSE)

[![Application demonstration on YouTube](https://img.youtube.com/vi/6T9xJBeij1U/0.jpg)](https://www.youtube.com/watch?v=6T9xJBeij1U)

<img width="1886" height="475" alt="Telegram Form Generator desktop editor" src="https://github.com/user-attachments/assets/fe2058da-66aa-44c7-9f09-747c10f6e074" />

## English

A free Python/Tkinter desktop editor for building standalone HTML questionnaires with Telegram and/or Google Sheets integrations. The application interface is in Russian. This is an AI-assisted portfolio prototype, not a hardened public survey platform.

### Features

- Free-text and single-choice questions, required fields, reordering and conditional visibility.
- 25+ form color themes, configurable fonts and 10 desktop editor themes.
- Save and reopen questionnaire projects as JSON; preview and export a standalone HTML file.
- Send responses to Telegram or an Apps Script-backed Google Sheet.
- Optional client-side password prompt and browser-local submission limit (not security controls).

### Quick start

**Windows:** download `questionnaire.generator_v1.exe` from the [v1.0 release](https://github.com/ProstoDaniil/telegram-form-generator/releases/tag/v1.0). The historical executable is unsigned; the editor does not require administrator rights. Verify download provenance and inspect the source; do not disable security software or add antivirus exclusions.

**From source:** Python 3 with Tkinter is required. No third-party runtime packages are needed.

```bash
git clone https://github.com/ProstoDaniil/telegram-form-generator.git
cd telegram-form-generator
python main.py
```

For a local Windows build:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --onefile --windowed --name questionnaire.generator_v1 main.py
```

The executable appears under `dist/`. This recipe does not guarantee a byte-identical historic binary.

### Integration and safety

1. Create questions, choose a layout and enable the desired integration.
2. For Telegram, use a disposable test bot and chat identifier. The connection-test button **sends a real Telegram message**. The historical implementation disables TLS certificate verification; do not use it with real credentials.
3. For Google Sheets, create a test sheet named `Ответы` with headers matching your question labels. Copy the bundled Apps Script into the spreadsheet's Apps Script editor and deploy according to your account's policy. Keep its URL private.
4. Preview and export the HTML using synthetic test data only.

**Important limitations:**

- Exported HTML contains the bot token, chat ID and Google web-app URL in client-side code; saved questionnaire JSON can also contain credentials and the password. Preview files on disk can retain them. Never publish or share these files with secrets. Revoke exposed tokens.
- The password is reversible Base64 encoding in JavaScript; the submission limit uses local storage. Neither provides authentication or security. A public form requires a backend with server-side secrets, verified TLS, access controls, validation and rate limiting.
- The bundled Apps Script does not authenticate senders. The browser's no-CORS request cannot reliably confirm that a row was stored.
- Use v1.0 only for local experiments with synthetic data and disposable credentials, never in production or for sensitive records or with untrusted respondents.

## Русский

Бесплатный настольный редактор на Python/Tkinter для создания HTML-анкет с интеграцией Telegram и/или Google Таблиц. Интерфейс на русском языке. Это прототип для портфолио, созданный при помощи AI-ассистентов, а не защищённая платформа для публичных опросов.

### Возможности

- Свободный ответ и выбор одного варианта, обязательные вопросы, изменение порядка и условный показ.
- Более 25 цветовых тем анкет, настройка шрифтов и 10 тем редактора.
- Сохранение проектов в JSON, предварительный просмотр и экспорт самостоятельного HTML-файла.
- Отправка ответов в Telegram и/или Google Таблицы через Apps Script.
- Необязательный пароль и ограничение отправки средствами браузера (не обеспечивают защиту).

### Запуск и сборка

**Windows:** скачайте `questionnaire.generator_v1.exe` из [релиза v1.0](https://github.com/ProstoDaniil/telegram-form-generator/releases/tag/v1.0). Историческая сборка не подписана; редактор не требует прав администратора. Проверяйте источник и код. Не отключайте антивирус и не добавляйте исключения.

**Из исходников:** необходим Python 3 с Tkinter, дополнительные библиотеки для работы не требуются.

```bash
git clone https://github.com/ProstoDaniil/telegram-form-generator.git
cd telegram-form-generator
python main.py
```

Самостоятельная сборка Windows EXE:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --onefile --windowed --name questionnaire.generator_v1 main.py
```

Файл появится в каталоге `dist/`. Побайтовое совпадение с историческим EXE не гарантируется.

### Настройка и ограничения безопасности

1. Создайте вопросы, выберите оформление и включите нужную интеграцию.
2. Для Telegram используйте отдельного тестового бота и идентификатор чата. Кнопка проверки **отправляет настоящее сообщение**. В v1.0 при проверке соединения отключена валидация TLS-сертификатов; не используйте её с рабочими секретами.
3. Для Google Таблиц создайте тестовый лист `Ответы` с заголовками, совпадающими с текстом вопросов. Скопируйте встроенный Apps Script в редактор сценариев и разверните согласно правилам вашего аккаунта. Не распространяйте URL веб-приложения.
4. Предварительно просмотрите и экспортируйте HTML, используя только тестовые данные.

**Важные ограничения:**

- В экспортированный HTML помещаются токен бота, ID чата и URL Google веб-приложения; JSON проекта может содержать эти секреты и пароль. Временные файлы предпросмотра также могут сохранять их. Не публикуйте и не пересылайте такие файлы с секретами. Раскрытые токены отзывайте.
- Пароль в JavaScript кодируется обратимым Base64, а ограничение отправки основано на локальном хранилище браузера. Это не аутентификация. Для публичной анкеты нужны серверная часть, хранение секретов на сервере, корректная TLS-проверка, контроль доступа, валидация и ограничение частоты запросов.
- Встроенный Apps Script не проверяет подлинность отправителя. Запрос браузера в режиме no-CORS не позволяет надёжно подтвердить запись строки.
- Используйте v1.0 только для локальных экспериментов с вымышленными данными и отдельными тестовыми учётными данными. Не используйте для рабочих, конфиденциальных или персональных данных и с недоверенными респондентами.

## Feedback / Обратная связь

[Issues](https://github.com/ProstoDaniil/telegram-form-generator/issues) — report bugs and suggest improvements / сообщайте об ошибках и предлагайте улучшения. Never attach credentials or populated forms / не прикладывайте секреты или заполненные анкеты.

## License / Лицензия

[MIT License](LICENSE) © 2024 ProstoDaniil.

## Screenshots / Скриншоты

Original Russian-language v1.0 form builder with fictitious questions and empty connection details. / Оригинальный русскоязычный интерфейс v1.0 с демонстрационными вопросами и пустыми реквизитами подключения.

![settings-ru](docs/screenshot-settings-ru.jpg)

![ru](docs/screenshot-ru.jpg)
