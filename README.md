# MagicFit — PWA strength training diary

A lightweight standalone web app (PWA) for tracking strength training with offline mode and two‑way synchronization with Google Sheets.

## Features
- **Programs and free mode:** track training using ready‑made programs (with quick exercise replacement in case of injury) or in free mode from the catalog.
- **Smart approach entry:**Hint about the last working weight and record, weight steppers (`±0.5` / `±1` kg) and repetitions, auto‑saving in `localStorage`.
- **Background rest timer:** auto‑start after recording a set with the planned time from the program and an audio signal (WAV track) that works on Android even when the screen is off.
- **Timer for static exercises:** built‑in countdown for exercises in seconds (e.g., planks) with audio signals in the last 3 seconds.
- **Timing tracking and analytics:** automatic recording of the exact time of each set, the actual rest interval and planned rest (`mm:ss`), with export to Google Sheets for calculating tonnage, 1RM, and progress charts.
- **Program editor:** changing the list of exercises, order, weights, and rest intervals directly in the app with cloud synchronization.

## Stack and architecture
- **Frontend:** Vanilla HTML / CSS / JavaScript (no external dependencies), PWA (`manifest.json` + `sw.js`).
- **Backend & DB:** Google Sheets + Google Apps Script (Web App API).
- **Hosting:** GitHub Pages.

## Connecting to your table
1. Open the app on your phone (it is recommended to add it to the home screen via the browser menu).
2. Go to **Settings** (gear icon) and specify the Google Apps Script web app URL (`/exec`) and `API_TOKEN` (if set).
3. Click “Save and check connection” — the programs and the latest working weights will be loaded automatically.

===

# MagicFit — PWA-дневник силовых тренировок

Лёгкое автономное веб-приложение (PWA) для учёта силовых тренировок с офлайн-режимом и двусторонней синхронизацией с Google Sheets.

## Возможности
- **Программы и свободный режим:** ведение тренировок по готовым программам (с быстрой заменой упражнений при травме) или в свободном режиме из каталога.
- **Умный ввод подходов:** подсказка последнего рабочего веса и рекорда, степперы веса (`±0.5` / `±1` кг) и повторений, автосохранение в `localStorage`.
- **Фоновый таймер отдыха:** автозапуск после записи подхода с плановым временем из программы и звуковым сигналом (WAV-трек), который срабатывает на Android даже при выключенном экране.
- **Таймер для статических упражнений:** встроенный обратный отсчёт для упражнений в секундах (например, планки) со звуковыми сигналами на последних 3 секундах.
- **Учёт таймингов и аналитика:** автоматическая фиксация точного времени каждого подхода, фактического интервала отдыха и планового отдыха (`mm:ss`) с выгрузкой в Google Sheets для расчёта тоннажа, 1ПМ и графиков прогресса.
- **Редактор программ:** изменение списка упражнений, порядка, весов и интервалов отдыха прямо в приложении с синхронизацией в облако.

## Стек и архитектура
- **Frontend:** Vanilla HTML / CSS / JavaScript (без внешних зависимостей), PWA (`manifest.json` + `sw.js`).
- **Backend & БД:** Google Sheets + Google Apps Script (Web App API).
- **Хостинг:** GitHub Pages.

## Подключение к своей таблице
1. Откройте приложение на телефоне (рекомендуется установить на главный экран через меню браузера).
2. Перейдите в **Настройки** (значок шестерёнки) и укажите URL веб-приложения Google Apps Script (`/exec`) и `API_TOKEN` (если задан).
3. Нажмите **«Сохранить и проверить связь»** — программы и последние рабочие веса загрузятся автоматически.
