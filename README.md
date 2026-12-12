# 🔍 Мониторинг конкурентов - AI Ассистент

MVP приложение для анализа конкурентной среды с поддержкой мультимодальности (текст и изображения).

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)
![Selenium](https://img.shields.io/badge/Selenium-4.15+-43B02A.svg)
![PyQt6](https://img.shields.io/badge/PyQt6-6.6+-41CD52.svg)
![ProxyAPI](https://img.shields.io/badge/AI-ProxyAPI%20(GPT--4o--mini)-purple.svg)

## 📋 Описание

Приложение позволяет:
- **Анализировать текст конкурентов** — получать структурированную аналитику с сильными/слабыми сторонами, уникальными предложениями и рекомендациями
- **Анализировать изображения** — баннеры, скриншоты сайтов, упаковки товаров с оценкой визуального стиля
- **Парсить сайты** — открывать страницу в headless Chrome, извлекать title, h1, первый абзац и делать скриншот
- **Хранить историю** — последние 10 запросов сохраняются для быстрого доступа
- **Использовать два интерфейса** — веб (FastAPI + Vanilla JS) и десктоп на PyQt6

## 🚀 Быстрый старт

### 1. Клонирование и установка зависимостей

```bash
# Клонируйте репозиторий и перейдите в папку проекта
cd competitor-monitor

# Создайте виртуальное окружение
python -m venv venv

# Активируйте окружение
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Установите зависимости
pip install -r requirements.txt
```

### 2. Настройка переменных окружения

Создайте файл `.env` в корне проекта (используйте `env.example.txt` как шаблон):

```env
PROXY_API_KEY=your_proxy_api_key_here
OPENAI_MODEL=gpt-4o-mini
OPENAI_VISION_MODEL=gpt-4o-mini
```

### 3. Запуск приложения

```bash
# Запуск сервера
python run.py
```

Приложение будет доступно по адресу: http://localhost:8000

### 4. Desktop-приложение (опционально)

```bash
# В отдельном терминале, backend уже должен быть запущен
cd desktop
pip install -r requirements.txt
python main.py
```

Подробности — в [desktop/README.md](desktop/README.md).

## 📁 Структура проекта

```
competitor-monitor/
├── backend/
│   ├── __init__.py
│   ├── main.py              # FastAPI приложение
│   ├── config.py            # Конфигурация
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py       # Pydantic модели
│   └── services/
│       ├── __init__.py
│       ├── proxy_api_service.py # Работа с ProxyAPI
│       ├── parser_service.py    # Парсинг веб-страниц
│       └── history_service.py   # Управление историей
├── desktop/
│   ├── main.py              # Главное окно PyQt6
│   ├── styles.py            # Тёмная тема с cyan акцентами
│   ├── api_client.py        # HTTP-клиент для backend API
│   ├── build.py             # Скрипт сборки .exe
│   ├── CompetitorMonitor.spec
│   ├── requirements.txt     # Зависимости
│   └── README.md            # Свой для desktop
├── frontend/
│   ├── index.html           # HTML страница
│   ├── styles.css           # Стили
│   └── app.js               # JavaScript логика
├── data/                    # Примеры изображений и текстов для тестов
├── run.py                   # Скрипт для запуска сервера разработки
├── requirements.txt         # Зависимости Python
├── env.example.txt          # Пример .env файла
├── history.json             # Файл истории (создаётся автоматически)
├── README.md                # Этот файл
└── docs.md                  # Документация API
```

## 🔧 Функциональность

### Анализ текста (`/analyze_text`)
- Принимает текст конкурента (минимум 10 символов)
- Возвращает:
  - Сильные стороны
  - Слабые стороны
  - Уникальные предложения
  - Рекомендации по улучшению
  - Общее резюме

### Анализ изображений (`/analyze_image`)
- Принимает изображения: PNG, JPG, GIF, WEBP
- Возвращает:
  - Описание изображения
  - Маркетинговые инсайты
  - Оценку визуального стиля (0-10)
  - Рекомендации

### Парсинг сайтов (`/parse_demo`)
- Принимает URL сайта (протокол `http(s)://` добавляется автоматически)
- Извлекает: title, h1, первый абзац (p)
- Автоматически анализирует извлечённый контент

### История (`/history`)
- Хранит последние 10 запросов
- Сохраняет тип запроса, краткое описание, время

## 🛠️ Технологии

- **Backend**: FastAPI, uvicorn, Python 3.11+
- **AI**: ProxyAPI модель `gpt-4o-mini`
- **Frontend**: Vanilla JS, CSS3
- **Парсинг**: Selenium 4 + headless Chrome, ChromeDriver через Selenium Manager
- **Desktop**: PyQt6 + requests
- **Валидация**: Pydantic

## 📖 API Документация

После запуска сервера доступна интерактивная документация:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

Подробная документация API в файле [docs.md](docs.md)

## ⚠️ Требования

- Python 3.11+ (проверено на 3.15)
- Установленный **Google Chrome** — для парсинга страниц
- Ключ **ProxyAPI** с доступом к `gpt-4o-mini`
- Интернет-соединение для работы AI и парсинга

> Для парсинга используется встроенный **Selenium Manager** (Selenium 4.15+),
> который сам подбирает и скачивает нужный ChromeDriver.
> Внешний `webdriver-manager` не требуется и удалён из зависимостей —
> он вызывал `powershell -NoProfile -EncodedCommand`, что блокируется антивирусами.
> Если нужен локальный драйвер, задайте `CHROMEDRIVER_PATH` в `.env`
> или добавьте `chromedriver.exe` в PATH.

## 📝 Лицензия

MIT License

