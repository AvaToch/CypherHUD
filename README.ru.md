<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-18181b?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-27272a?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=CypherHUD&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="CypherHUD">

# CypherHUD

Голосовой помощник Windows показывает ответы в плавающей панели.

<a href="https://github.com/AvaToch/CypherHUD/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-18181b?style=for-the-badge&labelColor=09090b" alt="Скачать"></a> <a href="https://github.com/AvaToch/CypherHUD/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Архитектура

Python и PySide6 выводят HUD. Vosk локально распознаёт фразу активации. Диалог обрабатывает облачный Gemini Live. Windows DPAPI шифрует сохранённый ключ и прокси для текущего пользователя Windows.

## Системные требования и ограничения

Windows 11 x64, микрофон, динамики, интернет и ключ Gemini с доступом к Live. Аудио и запрошенные данные экрана могут передаваться в облако. Закройте окна с личными данными. DPAPI не изолирует программы в той же учётной записи.

## Быстрый старт и руководство пользователя

1. Скачайте из одного релиза [CypherHUD-Setup.exe](https://github.com/AvaToch/CypherHUD/releases/latest/download/CypherHUD-Setup.exe) и [SHA256SUMS.txt](https://github.com/AvaToch/CypherHUD/releases/latest/download/SHA256SUMS.txt). В PowerShell сравните хеш с записью для этого файла. При расхождении остановитесь.

   ```powershell
   Get-FileHash .\CypherHUD-Setup.exe -Algorithm SHA256
   ```

2. Завершите старую копию через трей. Установите в отдельную папку. В настройках укажите ключ или задайте GEMINI_API_KEY, выберите доступную модель и аудиоустройства. Сохраните и перезапустите приложение.

3. Выберите активацию голосом, клавишей или оба способа. Скажите «сайфер» или используйте Alt+V. Ctrl+Alt+G переключает игровой режим. В нём голосовая активация отключена, для разговора удерживайте Alt+~.

4. Чтобы удалить сохранённый ключ, очистите поле и сохраните настройки. Отдельно уберите переменную окружения. Ранее раскрытый ключ отзовите у провайдера.

5. Отключите автозапуск, выйдите через трей и удалите Cypher HUD через установленные приложения Windows. Для сброса при закрытой программе переименуйте `%APPDATA%\JarvisHUD`. Там же хранятся история и память.

## Обратная связь и сообщения об ошибках

Укажите версию программы, сборку Windows, шаги воспроизведения, ожидаемый и фактический результат. Уберите ключи, личные пути и данные из снимков и логов.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/CypherHUD/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
