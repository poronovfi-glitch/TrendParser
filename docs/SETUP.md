# ⚙️ Инструкция по Установке TrendParser

## 📋 Содержание
- [Системные Требования](#системные-требования)
- [Установка Python](#установка-python)
- [Установка TrendParser](#установка-trendparser)
- [Настройка API](#настройка-api)
- [Первый Запуск](#первый-запуск)
- [Troubleshooting](#troubleshooting)

---

## 💻 Системные Требования

### Минимальные
- **ОС:** Windows 10+, macOS 10.14+, Linux (Ubuntu 20.04+)
- **Python:** 3.8 или новее
- **RAM:** 2GB свободной памяти
- **Диск:** 500MB свободного места
- **Интернет:** Стабильное соединение

### Рекомендуемые
- **Python:** 3.10+
- **RAM:** 4GB+
- **SSD:** для быстрой работы

---

## 🐍 Установка Python

### Windows

#### Вариант 1: С официального сайта
1. Скачать [Python](https://www.python.org/downloads/)
2. Запустить установщик
3. ✅ **Важно:** Отметить "Add Python to PATH"
4. Нажать "Install Now"

#### Проверка установки
```cmd
python --version
```

Должно вывести: `Python 3.x.x`

#### Вариант 2: Через Microsoft Store
1. Открыть Microsoft Store
2. Найти "Python 3.11"
3. Установить

---

### macOS

#### Вариант 1: Через Homebrew (Рекомендуется)
```bash
# Установить Homebrew (если нет)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Установить Python
brew install python@3.11
```

#### Вариант 2: С официального сайта
1. Скачать [Python для macOS](https://www.python.org/downloads/macos/)
2. Открыть .pkg файл
3. Следовать инструкциям

#### Проверка
```bash
python3 --version
```

---

### Linux (Ubuntu/Debian)

```bash
# Обновить систему
sudo apt update
sudo apt upgrade

# Установить Python и pip
sudo apt install python3 python3-pip python3-venv

# Проверка
python3 --version
pip3 --version
```

---

## 📦 Установка TrendParser

### Шаг 1: Клонирование Репозитория

```bash
# Перейти в желаемую директорию
cd ~

# Клонировать репозиторий
git clone https://github.com/YOUR_USERNAME/TrendParser.git

# Перейти в папку проекта
cd TrendParser
```

**Без Git?**
1. Скачать ZIP с GitHub
2. Распаковать
3. Открыть терминал в папке

---

### Шаг 2: Создание Виртуального Окружения

#### Windows
```cmd
# Создать venv
python -m venv venv

# Активировать
venv\Scripts\activate
```

#### macOS/Linux
```bash
# Создать venv
python3 -m venv venv

# Активировать
source venv/bin/activate
```

**Проверка активации:**
В начале строки терминала должно появиться `(venv)`

---

### Шаг 3: Установка Зависимостей

```bash
# Обновить pip
pip install --upgrade pip

# Установить зависимости
pip install -r requirements.txt
```

**Ожидаемый вывод:**
```
Successfully installed requests-2.31.0 pandas-2.0.0 ...
```

---

### Шаг 4: Проверка Установки

```bash
# Проверить установленные пакеты
pip list

# Должны быть: requests, pandas, python-dotenv и др.
```

---

## 🔑 Настройка API

### Шаг 1: Создать .env файл

```bash
# Скопировать пример
cp .env.example .env

# Открыть для редактирования
# Windows
notepad .env

# macOS
open -e .env

# Linux
nano .env
```

### Шаг 2: Заполнить API ключи

```bash
# Минимальная конфигурация для старта
TIKTOK_API_TYPE=rapidapi
TIKTOK_API_KEY=your_rapidapi_key_here
TIKTOK_API_HOST=tiktok-data.p.rapidapi.com

# Остальные можно оставить по умолчанию
MIN_VIEWS=100000
MIN_GROWTH=100.0
OUTPUT_FORMAT=csv
```

### Шаг 3: Получить API ключи

Следуйте инструкциям в [API_GUIDE.md](API_GUIDE.md)

**Быстрый старт с RapidAPI:**
1. Зарегистрироваться на [RapidAPI](https://rapidapi.com/)
2. Найти "TikTok API"
3. Subscribe to Free план
4. Скопировать API Key
5. Вставить в .env файл

---

## 🚀 Первый Запуск

### Тест 1: Проверка Конфигурации

```bash
# Создать тестовый скрипт
cat > test_config.py << 'EOF'
from dotenv import load_dotenv
import os

load_dotenv()

print("✅ Configuration Check:")
print(f"API Type: {os.getenv('TIKTOK_API_TYPE')}")
print(f"API Key: {os.getenv('TIKTOK_API_KEY', 'NOT SET')[:10]}...")
print(f"Min Views: {os.getenv('MIN_VIEWS')}")
print("\n✅ All settings loaded successfully!")
EOF

# Запустить
python test_config.py
```

**Ожидаемый результат:**
```
✅ Configuration Check:
API Type: rapidapi
API Key: sk-abc123...
Min Views: 100000

✅ All settings loaded successfully!
```

---

### Тест 2: Простой Парсинг (после реализации)

```python
# test_parser.py
from Parser.tiktok_parser import TikTokParser

parser = TikTokParser()
print("Testing TikTok connection...")

# Простой тест
result = parser.test_connection()
if result:
    print("✅ Connection successful!")
else:
    print("❌ Connection failed")
```

---

## 🎯 Структура Проекта

После установки у вас должна быть такая структура:

```
TrendParser/
├── venv/                    # Виртуальное окружение (не коммитится)
├── Parser/                  # Основной код
│   ├── __init__.py
│   ├── tiktok_parser.py    # (будет создан)
│   ├── analyzer.py         # (будет создан)
│   └── config.py           # (будет создан)
├── docs/                    # Документация
│   ├── SETUP.md            # Этот файл
│   ├── MVP_ROADMAP.md
│   └── API_GUIDE.md
├── examples/                # Примеры
├── tests/                   # Тесты
├── output/                  # Результаты (создастся автоматически)
├── .env                     # Ваши настройки (НЕ коммитить!)
├── .env.example             # Пример настроек
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🐛 Troubleshooting

### Проблема: "python: command not found"

**Windows:**
```cmd
# Использовать py вместо python
py --version
```

**macOS/Linux:**
```bash
# Использовать python3
python3 --version
```

---

### Проблема: "pip: command not found"

**Windows:**
```cmd
python -m pip --version
```

**macOS/Linux:**
```bash
python3 -m pip --version
```

---

### Проблема: "Permission denied"

**macOS/Linux:**
```bash
# Использовать --user flag
pip install --user -r requirements.txt

# Или использовать sudo (не рекомендуется)
sudo pip install -r requirements.txt
```

---

### Проблема: Виртуальное окружение не активируется

**Windows:**
```cmd
# Если ошибка "execution policy"
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Затем активировать снова
venv\Scripts\activate
```

**macOS/Linux:**
```bash
# Убедиться что venv создано
ls -la venv/

# Попробовать другую оболочку
bash
source venv/bin/activate
```

---

### Проблема: Ошибки при установке pandas

**Windows:**
```cmd
# Установить Visual C++ Build Tools
# Скачать с https://visualstudio.microsoft.com/visual-cpp-build-tools/
```

**macOS:**
```bash
# Установить xcode command line tools
xcode-select --install
```

**Linux:**
```bash
# Установить dev пакеты
sudo apt-get install python3-dev build-essential
```

---

### Проблема: .env файл не читается

```python
# Проверить путь
import os
print(os.path.exists('.env'))  # Должно быть True

# Проверить содержимое
with open('.env', 'r') as f:
    print(f.read())
```

---

### Проблема: SSL Certificate Error

```bash
# macOS
/Applications/Python\ 3.x/Install\ Certificates.command

# Linux
sudo apt-get install ca-certificates

# Windows - переустановить Python с опцией SSL
```

---

## 🔄 Обновление TrendParser

```bash
# Перейти в папку проекта
cd TrendParser

# Активировать venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Получить последние изменения
git pull origin main

# Обновить зависимости
pip install --upgrade -r requirements.txt
```

---

## 🗑 Удаление TrendParser

```bash
# Деактивировать venv (если активировано)
deactivate

# Удалить папку проекта
rm -rf TrendParser  # macOS/Linux
rmdir /s TrendParser  # Windows
```

---

## 📚 Дополнительные Ресурсы

### Python Обучение
- [Python.org Tutorial](https://docs.python.org/3/tutorial/)
- [Real Python](https://realpython.com/)
- [Python для начинающих (RU)](https://pythonworld.ru/)

### Git Обучение
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Learn Git Branching](https://learngitbranching.js.org/)

### API Работа
- [Requests Documentation](https://requests.readthedocs.io/)
- [HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

---

## ✅ Чеклист Готовности

Перед началом работы убедитесь:

- [ ] Python 3.8+ установлен
- [ ] Git установлен
- [ ] Репозиторий клонирован
- [ ] Виртуальное окружение создано и активировано
- [ ] Зависимости установлены
- [ ] .env файл создан и заполнен
- [ ] API ключи получены и настроены
- [ ] Тестовый скрипт запускается без ошибок

**Все готово? Отлично! 🎉**

Переходите к [MVP_ROADMAP.md](MVP_ROADMAP.md) для начала разработки.

---

## 💬 Нужна Помощь?

- 📝 [Создать Issue](https://github.com/YOUR_USERNAME/TrendParser/issues)
- 💬 [GitHub Discussions](https://github.com/YOUR_USERNAME/TrendParser/discussions)
- 📧 Email: support@trendparser.dev

---

**Версия:** 1.0
**Последнее обновление:** 2026-02-02
