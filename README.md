# Vibes для Windows

[**Скачать установщик для Windows x64**](https://github.com/Max1m11/Vibes-Windows/releases/latest/download/Vibes-Setup.exe) · [Все выпуски](https://github.com/Max1m11/Vibes-Windows/releases)

Скачайте только `Vibes-Setup.exe`. Выберите папку или оставьте предложенную. Установщик проверяет подпись выпуска и загружает необходимые компоненты. Приложение работает без Git, Node.js, Python и SDK на компьютере пользователя. В публичную сборку не входят ключи доступа. Для каталога укажите свой API-ключ TMDB в «Настройки» → «Каталог и поиск». Видео с компьютера открываются без ключа.

## Обновление в приложении

Откройте **Настройки → Обновления**. Vibes показывает размер загрузки и новую версию. Нажмите «Скачать», затем «Перезапустить и обновить». Повторная загрузка неизменившихся компонентов не требуется. Папка `data` содержит личные данные и остаётся на компьютере.

Релизы для Windows x64 подписаны ключом проекта. Пакеты проверяются по SHA-256. У установщика нет сертификата Windows Authenticode.

## Исходный код и лицензии

Код Windows-клиента и сборочные сценарии находятся в `Vibes-Source.zip` каждого выпуска. Приложение основано на [Vibes](https://github.com/olegsilver6/Vibes) и распространяется на условиях GPL-3.0. В комплекте используются [Electron](https://github.com/electron/electron), [VLC](https://www.videolan.org/vlc/download-sources.html), [TorrServer](https://github.com/YouROK/TorrServer), [Lampac NextGen](https://github.com/lampac-nextgen/lampac/releases/tag/1.93.2) и [ASP.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet/10.0). Лицензии отдельных компонентов входят в их пакеты.

This product uses the TMDB API but is not endorsed or certified by TMDB.
