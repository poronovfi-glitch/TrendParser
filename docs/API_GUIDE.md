# 🔌 API Guide - Получение и Настройка API Ключей

## 📋 Содержание
- [Обзор API](#обзор-api)
- [TikTok API Варианты](#tiktok-api-варианты)
- [Instagram API](#instagram-api-future)
- [Pinterest API](#pinterest-api-future)
- [Настройка](#настройка)

---

## 🎯 Обзор API

Для работы TrendParser необходим доступ к API социальных сетей. Существует несколько вариантов с разными ценами и ограничениями.

---

## 🎵 TikTok API Варианты

### Вариант 1: RapidAPI (Рекомендуется для начала)

**Преимущества:**
- ✅ 100 бесплатных запросов в день
- ✅ Простая регистрация
- ✅ Хорошая документация
- ✅ Надежность

**Стоимость:**
- Free: 100 requests/day ($0/month)
- Basic: 1,000 requests/day ($9.99/month)
- Pro: 10,000 requests/day ($49.99/month)

**Инструкция по подключению:**

#### Шаг 1: Регистрация
1. Перейти на [RapidAPI](https://rapidapi.com/)
2. Нажать "Sign Up" в правом верхнем углу
3. Зарегистрироваться через email или Google

#### Шаг 2: Найти TikTok API
1. В поиске ввести "TikTok API"
2. Выбрать "TikTok Data API" или "TikTok Scraper"
3. Перейти на страницу API

Рекомендуемые API:
- [TikTok Data API](https://rapidapi.com/data365/api/tiktok-data)
- [TikTok Scraper](https://rapidapi.com/tiktokhub/api/tiktok-scraper)

#### Шаг 3: Получить API Key
1. На странице API нажать "Subscribe to Test"
2. Выбрать Free план (или другой)
3. Скопировать "X-RapidAPI-Key" из раздела "Code Snippets"

#### Шаг 4: Тестирование
```bash
curl --request GET \
  --url 'https://tiktok-data.p.rapidapi.com/search/hashtag?hashtag=viral' \
  --header 'X-RapidAPI-Host: tiktok-data.p.rapidapi.com' \
  --header 'X-RapidAPI-Key: YOUR_API_KEY'
```

**Пример использования в Python:**
```python
import requests

url = "https://tiktok-data.p.rapidapi.com/search/hashtag"
headers = {
    "X-RapidAPI-Key": "YOUR_API_KEY",
    "X-RapidAPI-Host": "tiktok-data.p.rapidapi.com"
}
params = {"hashtag": "viral", "count": 20}

response = requests.get(url, headers=headers, params=params)
data = response.json()
```

---

### Вариант 2: Apify (Гибкий)

**Преимущества:**
- ✅ $5 бесплатных кредитов при регистрации
- ✅ Мощный scraper
- ✅ Можно собирать большие объемы
- ✅ Документация на русском

**Стоимость:**
- Free: $5 credits (~500-1000 видео)
- Starter: $49/month (100,000 credits)
- Scale: $499/month (1M credits)

**Инструкция по подключению:**

#### Шаг 1: Регистрация
1. Перейти на [Apify](https://apify.com/)
2. Создать аккаунт (email или Google)
3. Подтвердить email

#### Шаг 2: Найти TikTok Scraper
1. В Apify Store найти "TikTok Scraper"
2. Рекомендуемые:
   - [TikTok Scraper by Apify](https://apify.com/clockworks/tiktok-scraper)
   - [TikTok Trend API](https://apify.com/novi/tiktok-trend-api)

#### Шаг 3: Получить API Token
1. Перейти в Settings → Integrations → API
2. Скопировать "Personal API Token"

#### Шаг 4: Тестирование
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

# Запуск актера
run_input = {
    "hashtags": ["viral"],
    "resultsPerPage": 20
}

run = client.actor("clockworks/tiktok-scraper").call(run_input=run_input)

# Получение результатов
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

---

### Вариант 3: TikTok-Api (GitHub, Полностью Бесплатный)

**Преимущества:**
- ✅ Полностью бесплатно
- ✅ Без лимитов (теоретически)
- ✅ Open source
- ✅ Активная поддержка

**Недостатки:**
- ❌ Медленнее официальных API
- ❌ Риск блокировки
- ❌ Требует технических знаний
- ❌ Может перестать работать

**Инструкция по установке:**

#### Шаг 1: Установка
```bash
pip install TikTokApi
```

#### Шаг 2: Установка Playwright (для браузерной автоматизации)
```bash
python -m playwright install
```

#### Шаг 3: Использование
```python
from TikTokApi import TikTokApi
import asyncio

async def get_trending():
    async with TikTokApi() as api:
        # Поиск по хештегу
        hashtag = api.hashtag(name="viral")
        async for video in hashtag.videos(count=30):
            print(video.as_dict)

asyncio.run(get_trending())
```

**⚠️ Важно:**
- Используйте VPN для избежания блокировки
- Добавьте задержки между запросами
- Не делайте слишком много запросов сразу

---

### Вариант 4: Data365 API (Профессиональный)

**Преимущества:**
- ✅ Официальный партнер TikTok
- ✅ Высокая надежность
- ✅ Расширенная аналитика
- ✅ Техподдержка

**Стоимость:**
- Trial: 14 дней бесплатно
- Basic: $49/month
- Pro: $199/month
- Enterprise: Custom pricing

**Инструкция:**
1. Перейти на [Data365.co](https://data365.co/)
2. Зарегистрироваться
3. Выбрать TikTok API
4. Получить API ключ в Dashboard

---

## 📊 Сравнение API Вариантов

| Критерий | RapidAPI | Apify | GitHub Lib | Data365 |
|----------|----------|-------|------------|---------|
| **Цена (начало)** | $0 | $0 ($5 credits) | $0 | $0 (14d trial) |
| **Бесплатный лимит** | 100 req/day | ~500 videos | Unlimited* | Limited trial |
| **Надежность** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Скорость** | Быстро | Средне | Медленно | Быстро |
| **Сложность** | Легко | Средне | Сложно | Легко |
| **Риск бана** | Низкий | Низкий | Высокий | Очень низкий |
| **Документация** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |

**Рекомендация для MVP:** Начните с **RapidAPI** (100 req/day) + **GitHub Library** как backup.

---

## 📱 Instagram API (Future)

### Official Instagram Graph API

**Требования:**
- Facebook Developer аккаунт
- Бизнес аккаунт Instagram
- App Review (для некоторых функций)

**Инструкция:**

#### Шаг 1: Создать Facebook App
1. Перейти на [Facebook Developers](https://developers.facebook.com/)
2. Создать новое приложение
3. Добавить Instagram Basic Display или Instagram Graph API

#### Шаг 2: Получить Access Token
1. В настройках приложения
2. Instagram → Basic Display
3. Сгенерировать токен

#### Шаг 3: API Endpoints
```python
import requests

# Получить медиа по хештегу
url = f"https://graph.facebook.com/v18.0/ig_hashtag_search"
params = {
    "user_id": "YOUR_USER_ID",
    "q": "viral",
    "access_token": "YOUR_ACCESS_TOKEN"
}

response = requests.get(url, params=params)
```

**Лимиты:**
- 200 calls/hour per user
- 4800 calls/day per app

**Альтернативы:**
- Apify Instagram Scraper
- RapidAPI Instagram API
- Инsta-scraper (Python библиотека)

---

## 📌 Pinterest API (Future)

### Official Pinterest API

**Требования:**
- Pinterest Business аккаунт
- Подтвержденный сайт

**Инструкция:**

#### Шаг 1: Создать App
1. Перейти на [Pinterest Developers](https://developers.pinterest.com/)
2. Создать новое приложение
3. Получить App ID и Secret

#### Шаг 2: Авторизация
```python
from requests_oauthlib import OAuth2Session

client_id = "YOUR_CLIENT_ID"
redirect_uri = "YOUR_REDIRECT_URI"
authorization_base_url = "https://www.pinterest.com/oauth/"

pinterest = OAuth2Session(client_id, redirect_uri=redirect_uri)
authorization_url, state = pinterest.authorization_url(authorization_base_url)
```

#### Шаг 3: Trending Searches
```python
url = "https://api.pinterest.com/v5/trends/keywords"
headers = {
    "Authorization": f"Bearer {access_token}"
}
params = {
    "region": "US",
    "trend_type": "growing"
}

response = requests.get(url, headers=headers, params=params)
```

**Лимиты:**
- 1000 calls/hour
- Доступ к trending данным (официально)

---

## ⚙️ Настройка

### Создание .env файла

```bash
# Скопировать пример
cp .env.example .env

# Отредактировать .env
nano .env
```

### Пример .env конфигурации

```bash
# TikTok API Configuration
TIKTOK_API_TYPE=rapidapi         # rapidapi, apify, github, data365
TIKTOK_API_KEY=your_api_key_here
TIKTOK_API_HOST=tiktok-data.p.rapidapi.com

# Apify (если используете)
APIFY_TOKEN=your_apify_token

# Analysis Settings
MIN_VIEWS=100000
MIN_GROWTH=100.0
MIN_ENGAGEMENT=5.0

# Target Audience
TARGET_REGIONS=US,EU,RU
TARGET_AGE_GROUP=teens

# Output Settings
OUTPUT_DIR=output
OUTPUT_FORMAT=csv  # csv, json, excel

# Rate Limiting
MAX_REQUESTS_PER_MINUTE=10
RETRY_ATTEMPTS=3
RETRY_DELAY=5

# Logging
LOG_LEVEL=INFO
LOG_FILE=trendparser.log
```

### Проверка конфигурации

Создайте файл `check_config.py`:

```python
from Parser.config import Config

def check_config():
    """
    Проверка правильности настройки API
    """
    try:
        config = Config()
        config.validate()

        print("✅ Конфигурация валидна!")
        print(f"API Type: {config.TIKTOK_API_TYPE}")
        print(f"API Key: {config.TIKTOK_API_KEY[:10]}...")
        print(f"Min Views: {config.MIN_VIEWS}")
        print(f"Min Growth: {config.MIN_GROWTH}%")

        # Тест API подключения
        from Parser.tiktok_parser import TikTokParser
        parser = TikTokParser(config.TIKTOK_API_KEY, config.TIKTOK_API_TYPE)

        print("\n🔄 Тестирование подключения к API...")
        test_result = parser.test_connection()

        if test_result:
            print("✅ Подключение к API успешно!")
        else:
            print("❌ Ошибка подключения к API")

    except Exception as e:
        print(f"❌ Ошибка конфигурации: {e}")

if __name__ == "__main__":
    check_config()
```

Запуск проверки:
```bash
python check_config.py
```

---

## 🔒 Безопасность API Ключей

### ❌ НЕ ДЕЛАЙТЕ ТАК:

```python
# Hardcoded ключ в коде
api_key = "sk-1234567890abcdef"  # ПЛОХО!
```

```bash
# Коммит .env файла в git
git add .env  # ОПАСНО!
```

### ✅ ПРАВИЛЬНО:

```python
# Использование environment variables
import os
api_key = os.getenv('TIKTOK_API_KEY')
```

```bash
# .gitignore
echo ".env" >> .gitignore
```

### Дополнительные меры безопасности:

1. **Ротация ключей** - меняйте каждые 90 дней
2. **Разные ключи** для dev/production
3. **Мониторинг использования** - отслеживайте необычную активность
4. **Ограничение доступа** - используйте read-only ключи где возможно

---

## 📊 Мониторинг Использования API

### Создайте скрипт для отслеживания лимитов:

```python
# api_monitor.py

import requests
from datetime import datetime

class APIMonitor:
    def __init__(self, api_type, api_key):
        self.api_type = api_type
        self.api_key = api_key
        self.calls_today = 0
        self.calls_limit = self.get_limit()

    def get_limit(self):
        """Получить лимит для типа API"""
        limits = {
            'rapidapi_free': 100,
            'rapidapi_basic': 1000,
            'apify_free': 500,
            'github': float('inf')
        }
        return limits.get(self.api_type, 100)

    def increment(self):
        """Увеличить счетчик"""
        self.calls_today += 1

    def remaining(self):
        """Сколько осталось запросов"""
        return self.calls_limit - self.calls_today

    def reset_daily(self):
        """Сброс счетчика (вызывать каждый день)"""
        self.calls_today = 0

    def report(self):
        """Отчет по использованию"""
        usage_percent = (self.calls_today / self.calls_limit) * 100
        print(f"""
        === API Usage Report ===
        Calls Today: {self.calls_today}/{self.calls_limit}
        Remaining: {self.remaining()}
        Usage: {usage_percent:.1f}%
        Date: {datetime.now().strftime('%Y-%m-%d')}
        """)
```

---

## 🆘 Troubleshooting

### Проблема: "Invalid API Key"
**Решение:**
1. Проверьте правильность ключа
2. Убедитесь что нет лишних пробелов
3. Проверьте срок действия ключа
4. Перегенерируйте ключ если нужно

### Проблема: "Rate Limit Exceeded"
**Решение:**
1. Добавьте задержки между запросами
2. Используйте rate limiter
3. Upgrade план API
4. Переключитесь на другой API

### Проблема: "Unauthorized"
**Решение:**
1. Проверьте формат заголовков
2. Убедитесь что подписка активна
3. Проверьте permissions в API dashboard

### Проблема: GitHub Library не работает
**Решение:**
1. Обновите библиотеку: `pip install --upgrade TikTokApi`
2. Установите браузер: `python -m playwright install`
3. Используйте VPN
4. Добавьте user-agent

---

## 📚 Полезные Ссылки

### TikTok
- [TikTok for Developers](https://developers.tiktok.com/)
- [RapidAPI TikTok APIs](https://rapidapi.com/search/tiktok)
- [Apify TikTok Scrapers](https://apify.com/store?search=tiktok)
- [TikTok-Api GitHub](https://github.com/davidteather/TikTok-Api)

### Instagram
- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api)
- [Instagram Basic Display](https://developers.facebook.com/docs/instagram-basic-display-api)

### Pinterest
- [Pinterest Developers](https://developers.pinterest.com/)
- [Pinterest API Docs](https://developers.pinterest.com/docs/api/v5/)

---

## 💬 Помощь и Поддержка

Если возникли проблемы с настройкой API:

1. **GitHub Issues** - создайте issue с описанием проблемы
2. **Документация API** - проверьте официальную документацию
3. **Community** - спросите в Telegram/Discord чате проекта

---

**Версия:** 1.0
**Последнее обновление:** 2026-02-02
