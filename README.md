# 🚢 Import NorthWest Scripts - Система импорта данных морских перевозок

## 📋 Описание проекта

Система предназначена для автоматизированной обработки данных о морских контейнерных перевозках. Проект обрабатывает Excel файлы, содержащие информацию о контейнерных перевозках, и преобразует их в структурированный JSON формат с обогащением данных через внешние API и базы данных.

## ⚙️ Основной функционал

### 🔧 Блоки работ

1. **📊 Парсинг Excel файлов** - чтение и обработка файлов с данными о перевозках
2. **🔄 Нормализация данных** - приведение столбцов к единому формату и переименование
3. **🌐 Обогащение данных** - получение дополнительной информации о портах через микросервисы
4. **💾 Экспорт в JSON** - сохранение обработанных данных в структурированном формате
5. **🔍 Автоматический мониторинг** - непрерывная обработка новых файлов

### 📦 Обрабатываемые данные

Система работает с данными о:
- 🚢 Морских судах и рейсах
- 📦 Контейнерах (тип, размер, количество, номера)
- 🌍 Портах отправления и назначения
- 📋 Грузах и их классификации (ТНВЭД)
- 🏢 Отправителях и получателях
- 🏭 Экспедиторах и терминалах

## 📁 Структура проекта

```
import_nw_scripts/
├── scripts/                    # Python скрипты обработки
│   ├── flat_import_nw.py      # Основной скрипт парсинга Excel файлов
│   └── parsed.py              # Модуль обогащения данных портами
├── bash_dir/                  # Shell скрипты автоматизации
│   ├── run_import_nw.sh       # Демон непрерывной обработки
│   └── flat_import_nw.sh      # Скрипт обработки файлов
├── Dockerfile                 # Конфигурация Docker контейнера
├── requirements.txt           # Python зависимости
└── venv/                     # Виртуальное окружение Python
```

## 📚 Зависимости

### 🐍 Python пакеты
- `pandas` - работа с данными Excel/CSV
- `openpyxl` - чтение Excel файлов
- `clickhouse-connect` - подключение к ClickHouse
- `requests` - HTTP запросы к микросервисам
- `python-dotenv` - работа с переменными окружения
- `numpy` - математические операции

### 🌐 Внешние сервисы
- **🗄️ ClickHouse** - база данных для получения справочной информации о линиях
- **🔗 Микросервис портов** - API для определения портов по коносаментам

## 🔧 Переменные окружения

Для работы системы необходимо настроить следующие переменные:

```bash
# ClickHouse подключение
HOST=<clickhouse_host>
DATABASE=<database_name>
USERNAME_DB=<username>
PASSWORD=<password>

# Микросервис портов
IP_ADDRESS_CONSIGNMENTS=<service_ip>
PORT=<service_port>

# Пути обработки
XL_IDP_PATH_NW_IMPORT=<input_files_path>
XL_IDP_ROOT_NW_IMPORT=<project_root_path>
XL_IDP_PATH_DOCKER=<docker_path>

# Docker Compose (дополнительные переменные)
XL_IDP_PATH_NW_IMPORT_SCRIPTS=<path_to_scripts>
TOKEN_TELEGRAM=<telegram_bot_token>
XL_NW_IMPORT=<import_identifier>
```

## 🚀 Сборка и запуск

### 💻 Локальная разработка

1. **📥 Клонирование репозитория:**
```bash
git clone <repository_url>
cd import_nw_scripts
```

2. **🐍 Создание виртуального окружения:**
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate     # Windows
```

3. **📦 Установка зависимостей:**
```bash
pip install -r requirements.txt
```

4. **⚙️ Настройка переменных окружения:**
```bash
# Создайте файл .env с необходимыми переменными
cp .env.example .env
# Отредактируйте .env файл
```

5. **🎯 Запуск обработки отдельного файла:**
```bash
python3 scripts/flat_import_nw.py <path_to_excel_file> <output_json_directory>
```

6. **🔄 Запуск автоматической обработки:**
```bash
# Установите переменные окружения
export XL_IDP_ROOT_NW_IMPORT=$(pwd)
export XL_IDP_PATH_NW_IMPORT=<path_to_input_directory>

# Запустите демон
bash bash_dir/run_import_nw.sh
```

### 🐳 Docker-сборка

1. **🔨 Сборка образа:**
```bash
docker build --build-arg XL_IDP_PATH_DOCKER=<docker_path> -t import-nw-scripts .
```

2. **▶️ Запуск контейнера:**
```bash
docker run -d \
  -e HOST=<clickhouse_host> \
  -e DATABASE=<database_name> \
  -e USERNAME_DB=<username> \
  -e PASSWORD=<password> \
  -e IP_ADDRESS_CONSIGNMENTS=<service_ip> \
  -e PORT=<service_port> \
  -e XL_IDP_PATH_NW_IMPORT=<input_path> \
  -e XL_IDP_ROOT_NW_IMPORT=<root_path> \
  -v <host_input_path>:<container_input_path> \
  -v <host_output_path>:<container_output_path> \
  import-nw-scripts
```

### 🐙 Docker Compose

Для удобства развертывания можно использовать Docker Compose:

1. **📝 Создание docker-compose.yml:**
```yaml
version: '3.9'
services:
  import_nw:
    container_name: import_nw
    restart: always
    ports:
      - "8097:8097"
    volumes:
      - ${XL_IDP_PATH_NW_IMPORT_SCRIPTS}:${XL_IDP_PATH_DOCKER}
      - ${XL_IDP_ROOT_NW_IMPORT}:${XL_IDP_PATH_NW_IMPORT}
    environment:
      XL_IDP_ROOT_NW_IMPORT: ${XL_IDP_PATH_DOCKER}
      XL_IDP_PATH_NW_IMPORT: ${XL_IDP_PATH_NW_IMPORT}
      XL_NW_IMPORT: pkt
      TOKEN_TELEGRAM: ${TOKEN_TELEGRAM}
      HOST: ${HOST}
      DATABASE: ${DATABASE}
      USERNAME_DB: ${USERNAME_DB}
      PASSWORD: ${PASSWORD}
      IP_ADDRESS_CONSIGNMENTS: ${IP_ADDRESS_CONSIGNMENTS}
      PORT: ${PORT}
    build:
      context: import_nw
      dockerfile: ./Dockerfile
      args:
        XL_IDP_PATH_DOCKER: ${XL_IDP_PATH_DOCKER}
    command: bash -c "sh ${XL_IDP_PATH_DOCKER}/bash_dir/run_import_nw.sh"
    networks:
      - postgres
```

2. **🔧 Дополнительные переменные для .env:**
```bash
# Пути Docker Compose
XL_IDP_PATH_NW_IMPORT_SCRIPTS=./import_nw_scripts
XL_IDP_ROOT_NW_IMPORT=/path/to/input/data
XL_IDP_PATH_DOCKER=/app

# Telegram уведомления
TOKEN_TELEGRAM=your_telegram_bot_token

# Идентификатор импорта
XL_NW_IMPORT=pkt
```

3. **🚀 Запуск через Docker Compose:**
```bash
# Сборка и запуск
docker-compose up -d --build

# Просмотр логов
docker-compose logs -f import_nw

# Остановка сервиса
docker-compose down
```

4. **📊 Мониторинг контейнера:**
```bash
# Статус контейнера
docker-compose ps

# Вход в контейнер для отладки
docker-compose exec import_nw bash

# Перезапуск сервиса
docker-compose restart import_nw
```

## ⚙️ Механика работы

### 🔄 Процесс обработки файла

1. **👀 Мониторинг директории** - скрипт `flat_import_nw.sh` отслеживает папки:
   - `flat_import_nw/`
   - `flat_import_nw_tracking_update/`

2. **🔍 Обнаружение файлов** - поиск файлов форматов `.xls`, `.xlsx`, `.XLS`, `.xml`

3. **📊 Парсинг Excel** - скрипт `flat_import_nw.py`:
   - Читает Excel файл с помощью pandas
   - Переименовывает столбцы с русского на английский
   - Очищает и нормализует данные
   - Добавляет метаданные (имя файла, время обработки)

4. **🌐 Обогащение данных** - модуль `parsed.py`:
   - Определяет судоходную линию через ClickHouse
   - Получает информацию о портах через API микросервиса
   - Обрабатывает коносаменты и букинги

5. **💾 Сохранение результата** - запись в JSON файл

6. **📁 Перемещение файлов**:
   - ✅ Успешно обработанные → папка `done/`
   - ❌ С ошибками → переименование с префиксом `error_`

### 📝 Структура выходных данных

JSON файл содержит массив объектов со следующими полями:

```json
{
  "year": "2024",
  "month": "12",
  "line": "MSC",
  "ship_name": "MSC EMMA",
  "voyage": "001W",
  "tracking_seaport": "VLADIVOSTOK",
  "departure_country": "CHINA",
  "shipper_name": "COMPANY LTD",
  "consignee_name": "RECEIVER LLC",
  "goods_name": "ELECTRONICS",
  "container_type": "DRY",
  "container_size": "40",
  "container_count": 1,
  "teu": 2,
  "container_number": "MSCU1234567",
  "tnved": "8471300000",
  "direction": "import",
  "consignment": "MSC123456789",
  "is_empty": false,
  "goods_weight_with_package": 15000,
  "original_file_name": "import_data_2024.xlsx",
  "original_file_parsed_on": "2024-12-19 15:30:45",
  "is_auto_tracking": true,
  "is_auto_tracking_ok": true
}
```

## 📊 Логирование и мониторинг

Система логирует:
- ✅ Успешные подключения к ClickHouse
- 🌐 Запросы к микросервису портов
- ❌ Ошибки обработки файлов
- 📈 Статус обогащения данных

## 🛠️ Разработка и отладка

### 🧪 Тестирование отдельных модулей

```bash
# Тестирование парсинга Excel файла
python3 scripts/flat_import_nw.py test_file.xlsx output/

# Проверка подключения к ClickHouse
python3 -c "from scripts.parsed import clickhouse_client; clickhouse_client()"
```

### ⚠️ Обработка ошибок

Система обрабатывает:
- 🔌 Ошибки подключения к базам данных
- ⏱️ Таймауты API запросов
- 📄 Некорректные форматы Excel файлов
- 🔧 Отсутствующие переменные окружения

## 📋 Требования к входным данным

Excel файлы должны содержать столбцы:
- 📅 Год, Месяц
- 🚢 Линия, Судно, Рейс
- 🌍 Порт, Страна
- 🏢 Отправитель, Получатель, Экспедитор
- 📦 Груз, ИНН
- 📦 Контейнерная информация
- 🏷️ ТНВЭД коды
- ↔️ Направление (импорт/экспорт/каботаж)
- 📄 Коносамент

## ⚡ Производительность

- ⏱️ Обработка файла ~1000 строк: 2-5 минут
- 💾 Максимальный размер файла: ограничен памятью контейнера
- ⏰ Таймаут API запросов: 120 секунд
- 🔄 Интервал сканирования директории: 1 секунда 