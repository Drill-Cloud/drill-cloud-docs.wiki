Основная техническая документация Drill Cloud хранится в отдельном репозитории:
[Drill Cloud Docs](https://github.com/Drill-Cloud/drill-cloud-docs)

Репозиторий является единым источником актуальной информации. Изменения документации проходят обычное ревью через Pull Request.

## Основные разделы
- [Локальный контур](https://github.com/Drill-Cloud/drill-cloud-docs/blob/main/docs/local-development.md) — запуск Node-RED, MQTT broker, mqtt-ingest, cloud backend, TimescaleDB и frontend с серверной авторизацией Keycloak.
- [Сервисы и переменные окружения](https://github.com/Drill-Cloud/drill-cloud-docs/blob/main/docs/services.md) — назначение компонентов, используемые порты, MQTT-топики и минимальные настройки окружения.
- [Проверка системы](https://github.com/Drill-Cloud/drill-cloud-docs/blob/main/docs/testing.md) — ручной smoke-сценарий, автоматизированные E2E-тесты и подготовка тестовых данных.
- [Архитектура и репозитории](https://github.com/Drill-Cloud/drill-cloud-docs/blob/main/README.md) — общая схема системы и ссылки на сервисы Drill Cloud.

## Правило обновления
Wiki используется только как точка входа. Полные инструкции здесь не дублируются.
Если документация требует изменения:
1. Внести изменения в drill-cloud-docs.
2. Создать Pull Request.
3. Провести ревью.
4. После объединения изменений проверить актуальность ссылок на этой странице.
Секреты, пароли, токены, строки подключения и реальные учётные данные в документацию добавлять нельзя.