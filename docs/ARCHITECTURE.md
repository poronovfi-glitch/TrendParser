# 🏗 Архитектура TrendParser

## 📋 Содержание
- [Обзор Системы](#обзор-системы)
- [Компоненты](#компоненты)
- [Потоки Данных](#потоки-данных)
- [Технические Решения](#технические-решения)
- [Масштабирование](#масштабирование)

---

## 🎯 Обзор Системы

### Архитектурный Паттерн
**Pipeline Architecture (Конвейерная Архитектура)**

Система построена как последовательность этапов обработки данных:
```
Источники → Парсер → Анализатор → Экспортер → Результат
```

### Принципы Разработки
1. **KISS** (Keep It Simple, Stupid) - максимальная простота
2. **DRY** (Don't Repeat Yourself) - переиспользование кода
3. **SOLID** - объектно-ориентированные принципы
4. **Модульность** - независимые компоненты
5. **Расширяемость** - легко добавлять новые источники

---

## 🧩 Компоненты Системы

### 1. Parser Layer (Слой Парсинга)

#### 1.1 TikTokParser
**Назначение:** Получение данных из TikTok

**Класс:**
```python
class TikTokParser:
    """
    Парсер для получения данных из TikTok API
    """

    def __init__(self, api_key: str, api_type: str = 'rapidapi'):
        """
        Args:
            api_key: Ключ API
            api_type: Тип API (rapidapi, apify, github)
        """
        self.api_key = api_key
        self.api_type = api_type
        self.session = requests.Session()
        self.rate_limiter = RateLimiter()

    def search_by_hashtag(self, hashtag: str, limit: int = 100) -> List[Video]:
        """
        Поиск видео по хештегу

        Args:
            hashtag: Хештег для поиска (без #)
            limit: Максимальное количество видео

        Returns:
            Список объектов Video
        """
        pass

    def get_trending_videos(self, region: str = 'US', limit: int = 50) -> List[Video]:
        """
        Получение трендовых видео по региону

        Args:
            region: Код региона (US, RU, EU)
            limit: Количество видео

        Returns:
            Список трендовых видео
        """
        pass

    def get_video_details(self, video_id: str) -> Video:
        """
        Подробная информация о видео

        Args:
            video_id: ID видео в TikTok

        Returns:
            Объект Video с полными данными
        """
        pass

    def extract_products(self, description: str, hashtags: List[str]) -> List[str]:
        """
        Извлечение упоминаний товаров из описания

        Args:
            description: Описание видео
            hashtags: Список хештегов

        Returns:
            Список найденных товаров
        """
        pass
```

**Зависимости:**
- `requests` - HTTP запросы
- `python-dotenv` - конфигурация
- `time` - rate limiting
- `logging` - логирование

**Особенности:**
- Rate limiting для избежания бана
- Retry логика при ошибках
- Кэширование запросов (опционально)
- Поддержка нескольких API провайдеров

---

#### 1.2 InstagramParser (Future)
**Назначение:** Получение данных из Instagram

**Статус:** Планируется в v2.0

```python
class InstagramParser:
    def search_by_hashtag(self, hashtag: str) -> List[Post]:
        pass

    def get_trending_reels(self, region: str) -> List[Reel]:
        pass
```

---

#### 1.3 PinterestParser (Future)
**Назначение:** Получение данных из Pinterest

**Статус:** Планируется в v2.0

```python
class PinterestParser:
    def search_pins(self, query: str) -> List[Pin]:
        pass

    def get_trending_searches(self) -> List[str]:
        pass
```

---

### 2. Analyzer Layer (Слой Анализа)

#### 2.1 TrendAnalyzer
**Назначение:** Анализ и определение трендов

**Класс:**
```python
class TrendAnalyzer:
    """
    Анализатор трендов и метрик
    """

    def __init__(self, min_views: int = 100000, min_growth: float = 100.0):
        """
        Args:
            min_views: Минимальное количество просмотров
            min_growth: Минимальный рост в % для тренда
        """
        self.min_views = min_views
        self.min_growth = min_growth

    def calculate_engagement_rate(self, video: Video) -> float:
        """
        Расчет вовлеченности

        Formula: (likes + comments + shares) / views * 100

        Args:
            video: Объект видео

        Returns:
            Engagement rate в процентах
        """
        total_engagement = video.likes + video.comments + video.shares
        return (total_engagement / video.views) * 100

    def calculate_growth(self, current: int, previous: int) -> float:
        """
        Расчет роста метрики

        Formula: ((current - previous) / previous) * 100

        Args:
            current: Текущее значение
            previous: Предыдущее значение

        Returns:
            Рост в процентах
        """
        if previous == 0:
            return 0.0
        return ((current - previous) / previous) * 100

    def score_trend(self, video: Video, growth_data: dict) -> float:
        """
        Расчет общего score тренда (0-100)

        Учитывает:
        - Количество просмотров (30%)
        - Рост просмотров (40%)
        - Engagement rate (20%)
        - Свежесть контента (10%)

        Args:
            video: Объект видео
            growth_data: Данные о росте метрик

        Returns:
            Score от 0 до 100
        """
        pass

    def is_trending(self, video: Video, growth_data: dict) -> bool:
        """
        Определение является ли видео трендовым

        Args:
            video: Объект видео
            growth_data: История метрик

        Returns:
            True если тренд, False если нет
        """
        pass

    def categorize_product(self, product_name: str, description: str) -> str:
        """
        Определение категории товара

        Args:
            product_name: Название товара
            description: Описание

        Returns:
            Категория (Beauty, Fashion, Tech, Lifestyle, etc.)
        """
        pass

    def filter_by_audience(self, videos: List[Video], age_group: str) -> List[Video]:
        """
        Фильтрация по целевой аудитории

        Args:
            videos: Список видео
            age_group: Возрастная группа (teens, young_adults, etc.)

        Returns:
            Отфильтрованный список
        """
        pass
```

**Алгоритм Scoring:**
```python
def calculate_trend_score(video, growth_data):
    """
    Scoring Algorithm
    """
    # 1. Views Score (0-30 points)
    views_score = min(30, (video.views / 1_000_000) * 10)

    # 2. Growth Score (0-40 points)
    growth_rate = calculate_growth(video.views, growth_data['previous_views'])
    growth_score = min(40, (growth_rate / 500) * 40)

    # 3. Engagement Score (0-20 points)
    engagement = calculate_engagement_rate(video)
    engagement_score = min(20, (engagement / 10) * 20)

    # 4. Freshness Score (0-10 points)
    days_old = (datetime.now() - video.created_at).days
    freshness_score = max(0, 10 - days_old)

    total_score = views_score + growth_score + engagement_score + freshness_score
    return min(100, total_score)
```

---

### 3. Data Layer (Слой Данных)

#### 3.1 Models
**Назначение:** Структуры данных

**Модели:**

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional

@dataclass
class Video:
    """Модель видео из TikTok"""
    id: str
    author: str
    description: str
    hashtags: List[str]
    views: int
    likes: int
    comments: int
    shares: int
    created_at: datetime
    url: str
    region: str
    products: List[str] = None

    @property
    def engagement_rate(self) -> float:
        """Вычисляемое свойство - engagement rate"""
        total = self.likes + self.comments + self.shares
        return (total / self.views) * 100 if self.views > 0 else 0

@dataclass
class Trend:
    """Модель тренда"""
    product_name: str
    category: str
    hashtags: List[str]
    total_views: int
    total_videos: int
    avg_engagement: float
    growth_rate: float
    trend_score: float
    regions: List[str]
    sample_videos: List[Video]
    discovered_at: datetime

    def to_dict(self) -> dict:
        """Конвертация в словарь для экспорта"""
        return {
            'product': self.product_name,
            'category': self.category,
            'hashtags': ','.join(self.hashtags),
            'views': self.total_views,
            'videos': self.total_videos,
            'engagement': f"{self.avg_engagement:.2f}%",
            'growth': f"{self.growth_rate:.1f}%",
            'score': f"{self.trend_score:.1f}",
            'regions': ','.join(self.regions),
            'discovered': self.discovered_at.strftime('%Y-%m-%d')
        }

@dataclass
class AnalysisResult:
    """Результат анализа"""
    trends: List[Trend]
    total_videos_analyzed: int
    date_range: dict
    filters_applied: dict
    generated_at: datetime
```

---

#### 3.2 Storage (Future)
**Назначение:** Хранение исторических данных

**Для MVP:** Простые CSV/JSON файлы

**Для v2.0:** SQLite база данных

```python
class TrendDatabase:
    """
    SQLite база для хранения истории трендов
    """

    def __init__(self, db_path: str = 'trends.db'):
        self.db_path = db_path
        self.init_database()

    def save_trend(self, trend: Trend):
        """Сохранить тренд в БД"""
        pass

    def get_trend_history(self, product_name: str, days: int = 30) -> List[Trend]:
        """Получить историю тренда"""
        pass

    def get_trending_products(self, date: datetime) -> List[Trend]:
        """Получить тренды на дату"""
        pass
```

**Схема БД:**
```sql
CREATE TABLE trends (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_name TEXT NOT NULL,
    category TEXT,
    total_views INTEGER,
    total_videos INTEGER,
    avg_engagement REAL,
    growth_rate REAL,
    trend_score REAL,
    discovered_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE videos (
    id TEXT PRIMARY KEY,
    trend_id INTEGER,
    author TEXT,
    views INTEGER,
    likes INTEGER,
    comments INTEGER,
    shares INTEGER,
    created_at TIMESTAMP,
    FOREIGN KEY (trend_id) REFERENCES trends(id)
);

CREATE TABLE hashtags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    trend_id INTEGER,
    hashtag TEXT,
    FOREIGN KEY (trend_id) REFERENCES trends(id)
);
```

---

### 4. Export Layer (Слой Экспорта)

#### 4.1 DataExporter
**Назначение:** Экспорт результатов в разные форматы

**Класс:**
```python
class DataExporter:
    """
    Экспортер данных в различные форматы
    """

    def to_csv(self, results: AnalysisResult, filepath: str):
        """
        Экспорт в CSV

        Args:
            results: Результаты анализа
            filepath: Путь к файлу
        """
        import pandas as pd

        data = [trend.to_dict() for trend in results.trends]
        df = pd.DataFrame(data)
        df.to_csv(filepath, index=False, encoding='utf-8-sig')

    def to_json(self, results: AnalysisResult, filepath: str):
        """
        Экспорт в JSON

        Args:
            results: Результаты анализа
            filepath: Путь к файлу
        """
        import json

        data = {
            'metadata': {
                'generated_at': results.generated_at.isoformat(),
                'total_videos': results.total_videos_analyzed,
                'date_range': results.date_range,
                'filters': results.filters_applied
            },
            'trends': [trend.to_dict() for trend in results.trends]
        }

        with open(filepath, 'w', encoding='utf-8') as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

    def to_excel(self, results: AnalysisResult, filepath: str):
        """
        Экспорт в Excel с форматированием

        Args:
            results: Результаты анализа
            filepath: Путь к файлу
        """
        import pandas as pd

        with pd.ExcelWriter(filepath, engine='xlsxwriter') as writer:
            # Основные данные
            df = pd.DataFrame([t.to_dict() for t in results.trends])
            df.to_excel(writer, sheet_name='Trends', index=False)

            # Метаданные
            meta_df = pd.DataFrame([results.filters_applied])
            meta_df.to_excel(writer, sheet_name='Metadata', index=False)

    def to_html_report(self, results: AnalysisResult, filepath: str):
        """
        Генерация HTML отчета

        Args:
            results: Результаты анализа
            filepath: Путь к HTML файлу
        """
        pass
```

---

### 5. Utility Layer (Вспомогательные Компоненты)

#### 5.1 RateLimiter
**Назначение:** Контроль частоты запросов

```python
class RateLimiter:
    """
    Rate limiter для соблюдения лимитов API
    """

    def __init__(self, max_requests: int, time_window: int):
        """
        Args:
            max_requests: Максимум запросов
            time_window: Временное окно в секундах
        """
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = []

    def wait_if_needed(self):
        """Ожидание если достигнут лимит"""
        pass
```

#### 5.2 Logger
**Назначение:** Логирование событий

```python
import logging

def setup_logger(name: str, log_file: str = 'trendparser.log'):
    """
    Настройка логгера
    """
    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)

    # File handler
    fh = logging.FileHandler(log_file)
    fh.setLevel(logging.INFO)

    # Console handler
    ch = logging.StreamHandler()
    ch.setLevel(logging.WARNING)

    # Formatter
    formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    )
    fh.setFormatter(formatter)
    ch.setFormatter(formatter)

    logger.addHandler(fh)
    logger.addHandler(ch)

    return logger
```

#### 5.3 ConfigManager
**Назначение:** Управление конфигурацией

```python
from dotenv import load_dotenv
import os

class Config:
    """
    Конфигурация приложения
    """

    def __init__(self):
        load_dotenv()

        # API Settings
        self.TIKTOK_API_KEY = os.getenv('TIKTOK_API_KEY')
        self.TIKTOK_API_TYPE = os.getenv('TIKTOK_API_TYPE', 'rapidapi')

        # Analysis Settings
        self.MIN_VIEWS = int(os.getenv('MIN_VIEWS', 100000))
        self.MIN_GROWTH = float(os.getenv('MIN_GROWTH', 100.0))
        self.MIN_ENGAGEMENT = float(os.getenv('MIN_ENGAGEMENT', 5.0))

        # Output Settings
        self.OUTPUT_DIR = os.getenv('OUTPUT_DIR', 'output')
        self.OUTPUT_FORMAT = os.getenv('OUTPUT_FORMAT', 'csv')

        # Rate Limiting
        self.MAX_REQUESTS_PER_MINUTE = int(os.getenv('MAX_REQUESTS_PER_MINUTE', 10))

    def validate(self):
        """Валидация конфигурации"""
        if not self.TIKTOK_API_KEY:
            raise ValueError("TIKTOK_API_KEY not set")
```

---

## 🔄 Потоки Данных

### Основной Поток (Main Flow)

```
┌─────────────────┐
│  User Input     │
│  (CLI/Script)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Config Manager │
│  Load settings  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  TikTokParser   │
│  Fetch videos   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Raw Videos     │
│  (List[Video])  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  TrendAnalyzer  │
│  Analyze & Score│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trends         │
│  (List[Trend])  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DataExporter   │
│  Export results │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Output Files   │
│  (CSV/JSON)     │
└─────────────────┘
```

### Поток с Кэшированием (Future)

```
Parser → Cache Check → [Hit] → Return cached
                     ↓
                   [Miss]
                     ↓
                   API Call
                     ↓
                 Save to Cache
                     ↓
                   Return
```

---

## 🛠 Технические Решения

### 1. Обработка Ошибок

**Стратегия:**
- Retry с exponential backoff для API запросов
- Graceful degradation при частичных ошибках
- Детальное логирование всех ошибок

```python
from functools import wraps
import time

def retry_on_error(max_retries=3, backoff_factor=2):
    """
    Decorator для retry логики
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    wait_time = backoff_factor ** attempt
                    logging.warning(f"Attempt {attempt + 1} failed: {e}. Retrying in {wait_time}s...")
                    time.sleep(wait_time)
        return wrapper
    return decorator
```

### 2. Performance Optimization

**Стратегии:**
- Batch processing видео (группами по 50)
- Асинхронные запросы где возможно (asyncio)
- Кэширование результатов API
- Lazy loading больших датасетов

```python
import asyncio
import aiohttp

async def fetch_videos_async(video_ids: List[str]) -> List[Video]:
    """
    Асинхронное получение видео (для v2.0)
    """
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_video(session, vid) for vid in video_ids]
        return await asyncio.gather(*tasks)
```

### 3. Data Validation

**Валидация входных данных:**

```python
from pydantic import BaseModel, validator

class VideoInput(BaseModel):
    """
    Валидация данных видео через Pydantic
    """
    id: str
    views: int
    likes: int

    @validator('views')
    def views_must_be_positive(cls, v):
        if v < 0:
            raise ValueError('Views must be positive')
        return v
```

---

## 📈 Масштабирование

### Фаза 1: MVP (1-100 пользователей)
- Локальное выполнение
- Файловое хранилище
- Синхронные запросы

### Фаза 2: v1.0 (100-1,000 пользователей)
- SQLite база данных
- Асинхронные запросы
- Scheduled jobs (cron)

### Фаза 3: v2.0 (1,000-10,000 пользователей)
- PostgreSQL/MySQL
- Redis кэш
- Celery для фоновых задач
- Docker контейнеризация

### Фаза 4: v3.0 (10,000+ пользователей)
- Kubernetes оркестрация
- Микросервисная архитектура
- Message queue (RabbitMQ/Kafka)
- CDN для статики
- Load balancing

---

## 🔒 Безопасность

### Хранение Credentials
```python
# ❌ ПЛОХО - hardcoded
api_key = "sk-123456789"

# ✅ ХОРОШО - environment variables
api_key = os.getenv('TIKTOK_API_KEY')
```

### API Keys Protection
- Никогда не коммитить .env файлы
- Использовать .gitignore
- Валидация API ключей при старте
- Шифрование чувствительных данных

### Rate Limiting
- Соблюдение лимитов API
- Exponential backoff
- Мониторинг usage

---

## 📊 Мониторинг и Метрики

### Ключевые Метрики

```python
class Metrics:
    """
    Метрики производительности
    """

    def __init__(self):
        self.api_calls = 0
        self.cache_hits = 0
        self.cache_misses = 0
        self.errors = 0
        self.trends_found = 0
        self.execution_time = 0

    def report(self):
        """Отчет по метрикам"""
        cache_hit_rate = (self.cache_hits / (self.cache_hits + self.cache_misses)) * 100
        print(f"""
        === TrendParser Metrics ===
        API Calls: {self.api_calls}
        Cache Hit Rate: {cache_hit_rate:.1f}%
        Errors: {self.errors}
        Trends Found: {self.trends_found}
        Execution Time: {self.execution_time:.2f}s
        """)
```

---

## 🧪 Тестирование

### Unit Tests
```python
import unittest

class TestTrendAnalyzer(unittest.TestCase):

    def setUp(self):
        self.analyzer = TrendAnalyzer()

    def test_engagement_calculation(self):
        video = Video(
            id='1',
            views=1000,
            likes=100,
            comments=20,
            shares=10
        )
        engagement = self.analyzer.calculate_engagement_rate(video)
        self.assertEqual(engagement, 13.0)

    def test_growth_calculation(self):
        growth = self.analyzer.calculate_growth(200, 100)
        self.assertEqual(growth, 100.0)
```

### Integration Tests
- Тестирование полного pipeline
- Мокирование API ответов
- Проверка форматов экспорта

---

**Версия:** 1.0
**Последнее обновление:** 2026-02-02
