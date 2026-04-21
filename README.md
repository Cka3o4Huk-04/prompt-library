# 🧠 Prompt Library — Петр Шкреба

> Коллекция профессиональных промптов для AI-разработки

[![GitHub](https://img.shields.io/badge/GitHub-Cka3o4Huk--04-181717?logo=github)](https://github.com/Cka3o4Huk-04)
[![Version](https://img.shields.io/badge/version-v1.0-blue)](./cards/microservice-tz-card.md)

---

## 📚 Содержание библиотеки

| Промпт | Версия | Теги | Карточка |
|--------|--------|------|----------|
| Генератор ТЗ для микросервиса | v1.0 | `#tech-spec` `#backend` `#CLEAR` | [📄 Смотреть](./cards/microservice-tz-card.md) |

---

## 🎓 Домашнее задание: CLEAR-рефакторинг промпта

### Обязательная часть
- [Шаблон промпта](./prompts/microservice-tz-template.md) — готов к использованию

### Дополнительная часть (выполнена)
- ✅ Карточка промпта с метаданными
- ✅ Примеры входа/выхода
- ✅ 3 тест-кейса в YAML

---

## 🚀 Быстрый старт

Скопируй шаблон и подставь переменные:

```bash
{{service_name}} = "Payment Service"
{{entities}} = "Transaction, Wallet, Refund"
{{rps}} = "1000"
{{language_framework}} = "Go + Echo"
{{database_type}} = "PostgreSQL + MongoDB"