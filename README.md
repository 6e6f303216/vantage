# Vantage

Минималистичный дашборд портфеля для Т-Инвестиций. Один HTML-файл, обёрнутый в Android APK через Capacitor.

[![Скачать APK](https://img.shields.io/badge/Скачать-APK-a6e3a1?style=for-the-badge&labelColor=181825&logo=android&logoColor=a6e3a1)](https://github.com/6e6f303216/vantage/releases/latest)
[![Сайт](https://img.shields.io/badge/Сайт-darnitsyn.ru-89b4fa?style=for-the-badge&labelColor=181825)](https://darnitsyn.ru)
[![Boosty](https://img.shields.io/badge/Поддержать-Boosty-cba6f7?style=for-the-badge&labelColor=181825&logo=boosty&logoColor=cba6f7)](https://boosty.to/wondermakers/donate)

<p align="center">
  <img src="preview.jpeg" width="320" alt="Vantage interface" />
</p>

## Что показывает

- Общий баланс и ожидаемый пассивный доход в месяц
- Средняя YTM, средняя купонная доходность и разница с ключевой ставкой ЦБ РФ
- Распределение активов (облигации, фонды, акции)
- Оценка риска портфеля с учётом концентрации и разбивка по эмитентам
- График выплат по месяцам
- Структура облигаций (фикс / флоатеры) и доли эмитентов с учётом фондов

## Приватность

Приложение работает полностью локально. Read-only токен Т-Инвестиций никуда не передаётся — запросы идут напрямую в API брокера и ЦБ РФ.

## Установка

1. Скачайте `vantage.apk` из раздела [Releases](https://github.com/6e6f303216/vantage/releases/latest).
2. Выпустите токен с правами **только на чтение** в настройках Т-Инвестиций и вставьте его в приложении.
