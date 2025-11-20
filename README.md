📘 Логирование в проекте

В проекте используется кастомный модуль логирования, расположенный в:

src/logging_config.py


Он обеспечивает:

🔹 Структурированные JSON-логи

🔹 Вывод логов в stdout (удобно для Docker/Kubernetes)

🔹 Создание отдельного лог-файла для каждого модуля

🔹 Автоматическое создание директории data/logs/

🔹 Отсутствие дублирования хендлеров

📁 Где хранятся логи

Все лог-файлы находятся в:

data/logs/

Для каждого модуля создаётся свой лог-файл

Например:

Модуль	Лог-файл
telegramQRbot.utils.create_qr.create_QR	data/logs/telegramQRbot_utils_create_qr_create_QR.log
db.manager	data/logs/db_manager.log
bot.handlers.start	data/logs/bot_handlers_start.log

Названия автоматически приводятся к безопасному формату
(. заменяется на _).

📤 Куда выводятся логи

Логи выводятся одновременно:

в stdout (например, видно через docker logs или в консоли)

в JSON-файл, специфичный для модуля

🧰 Как использовать логгер в модуле

В любом Python-файле достаточно двух строчек:

from logging_config import get_logger

logger = get_logger(__name__)


Теперь можно писать логи:

logger.info("Генерация QR-кода началась")
logger.error("Ошибка при создании QR", exc_info=True)

📄 Пример создаваемой строки лога (JSON)
{
  "time": "2025-11-21 20:18:45,123",
  "level": "INFO",
  "logger": "telegramQRbot.utils.create_qr.create_QR",
  "message": "Генерация QR-кода началась",
  "filename": "create_QR.py",
  "lineno": 12,
  "module": "create_QR",
  "funcName": "create_qr"
}

⚙️ Как это работает внутри

В logging_config.py определена функция:

get_logger(name: str) -> logging.Logger


Она:

создаёт логгер с именем модуля __name__

добавляет JSON-formatter

добавляет два хендлера:

StreamHandler → stdout

FileHandler → ${PROJECT_ROOT}/data/logs/<module_name>.log

предотвращает повторное добавление хендлеров (нет дублирования логов)

✔ Итог

Логи структурированы

Разнесены по файлам

Готовы к сбору в Docker/K8s

Удобны для анализа

Импорт логгера занимает всего две строки

Если хочешь — могу добавить разделы в README про уровни логирования, формат JSON, или описать best practices для логирования в aiogram или FastAPI.