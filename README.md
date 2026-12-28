> **Superseded.** This is the original coursework version. The maintained continuation lives at
> [SamDerden/Fraud_Detection_with-XAI_and_LLM](https://github.com/SamDerden/Fraud_Detection_with-XAI_and_LLM).
> This repository is archived and kept for authorship record.

# Сервис детекции подозрительных транзакций в банке с объяснимостью (XAI) и LLM-слоем

## Описание проекта
Мы разрабатываем интеллектуальную систему для банка, которая в реальном времени определяет мошеннические транзакции. 

## Бизнес-цель
Снизить финансовые потери банка от мошенничества и уменьшить время ручной проверки алертов для операционистов за счет автоматической генерации пояснений.

## Команда и роли
*   **Участник 1 (Архитектор / AI Engineer):** Архитектура сервиса, API-контракты, деплой.
*   **Участник 2 (Data Scientist / ML Engineer):** Данные, обучение CatBoost, трекинг в MLflow.
*   **Участник 3 (QA / XAI Engineer):** Тестирование модели, интеграция с LLM, объяснимость.
*   **Участник 4 (MLOps / Tech Lead):** Мониторинг, валидация данных, документация, CI/CD.

## Технологический стек
*   **ML-ядро:** CatBoost (классический ML, табличные данные).
*   **XAI / LLM-слой:** Grok API для генерации текстовых объяснений.
*   **Сервис:** FastAPI, Docker.
*   **MLOps:** MLflow (трекинг экспериментов), Great Expectations (валидация данных), Evidently (мониторинг дрейфа).
*   **Тесты:** Pytest.

## Структура репозитория
```text
├── README.md                        # Этот файл
├── docs/                            # Отчеты по лекциям и итоговая документация
│   ├── 01_lifecycle.md              # Жизненный цикл ИИ-системы
│   ├── 02_architecture.md           # Архитектура сервиса
│   ├── 03_contract.md               # Контракт ML-сервиса
│   ├── 04_mlops_profile.md          # MLOps-профиль компании
│   ├── 05_experiments_mlflow.md     # MLOps эксперименты
│   ├── 06_data_validation.md        # Валидация данных
│   ├── 07_model_testing.md          # Валидация данных
│   ├── 08_testing_strategy.md       # Стратегия тестирования
│   ├── 09_api_for_ML.md             # Проектирование API для ML
│   ├── 10_deploy_strategy.md        # Стратегия деплоя
│   ├── 11, 12_deploy_and_support.md # Деплой и поддержка
│   ├── 13_drift_strategy.md         # Стратегия обнаружения дрейфа
│   ├── 14_AI_agent.md               # Проектирование ИИ агента
│   ├── 15_prompt_engineering.md     # Использование ИИ-ассистентов и промпт-инжиниринг
│   ├── 16_vibe_coding.md            # Ответственный ИИ, мониторинг и ограничения
