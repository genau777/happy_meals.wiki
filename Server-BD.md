# Сервер БД

## Серверная часть + База данных

- **Язык:** C++ + Qt (QtNetwork, QtSql)
- **БД:** SQLite (`data/dishes.sqlite`)
- **Паттерн:** Singleton (для БД)
- **Порт:** 33333
- **Формат команд:** `команда:параметры`

### Основные команды:
- `reg:login,password,email`
- `auth:login,password`
- `get_dish:ingredients;cuisines;maxTime`
- `get_stat`

**Реализовано:** Хакимов + Кузовков