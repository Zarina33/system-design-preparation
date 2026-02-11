# System Design: Система ранжирования ленты новостей

> Senior ML Engineer — фокус на ML-специфику и real-time обработку данных

---

## 1. Clarification: Основные требования и масштабы

### Основные требования

- **Функциональные:**
  - Персонализация: ранжирование по интересам пользователя
  - Актуальность: учёт свежести новостей
  - Разнообразие: минимизация однотипного контента
  - Эксплорация: добавление нового контента для изучения предпочтений

- **Нефункциональные:**
  - Latency: <100 ms (p99)
  - Доступность: SLA 99.9%+
  - Real-time: фичи и сигналы обрабатываются в онлайн

### Масштабы (оценка)

| Метрика | Оценка | Комментарий |
|---------|--------|-------------|
| DAU | 10M–100M | Крупная соцсеть/медиа |
| QPS на inference | 50K–500K | ~5–10 запросов на пользователя/сессию |
| Новостей/день | 100K–1M | Источники + UGC |
| Размер модели | 1–50 GB | Зависит от архитектуры |

---

## 2. High-level Architecture

### Основные компоненты

1. **Data Pipeline (Real-time + Batch)**
   - Kafka / Flink / Spark Streaming для стриминга
   - События: просмотры, клики, скролл, время просмотра, реакции
   - Batch: ежедневная агрегация, офлайн-метрики

2. **Feature Store**
   - Онлайн: Redis / Cassandra / DynamoDB для низкой латентности
   - Офлайн: Hive / Delta Lake для тренировок
   - Консистентность офлайн/онлайн через единые определения фичей

3. **Inference Service**
   - gRPC/REST API
   - Кэш результатов (Redis) для «горячих» пользователей
   - Batch inference для офлайн-переоценки

4. **Training Pipeline**
   - Offline: ежедневные/еженедельные обучающие пайплайны
   - Online: периодическое обновление весов или частичная онлайн-обучение
   - Хранилище логов (S3/HDFS) и формализованные признаки (feature logs)

### Архитектурная схема (Mermaid)

```mermaid
flowchart TB
    subgraph "Data Ingestion Layer"
        UI[User Interactions] --> Kafka1[Kafka - Events]
        CMS[Content CMS] --> Kafka2[Kafka - Content]
    end

    subgraph "Stream Processing"
        Kafka1 --> Flink[Apache Flink]
        Kafka2 --> Flink
        Flink --> OnlineFS[(Online Feature Store<br/>Redis/Cassandra)]
    end

    subgraph "Batch Processing"
        Kafka1 --> S3[(S3 / HDFS)]
        S3 --> Spark[Spark Batch]
        Spark --> OfflineFS[(Offline Feature Store<br/>Delta/Hive)]
    end

    subgraph "ML Training"
        OfflineFS --> Training[Training Pipeline]
        Training --> ModelRegistry[(Model Registry)]
        ModelRegistry --> InferenceSvc[Inference Service]
    end

    subgraph "Serving Layer"
        API[API Gateway] --> InferenceSvc
        InferenceSvc --> OnlineFS
        InferenceSvc --> Cache[(Redis Cache)]
        InferenceSvc --> RankedFeed[Ranked News Feed]
    end

    subgraph "Monitoring"
        Prometheus[Prometheus]
        InferenceSvc --> Prometheus
        Flink --> Prometheus
    end
```

---

## 3. Data & ML

### Фичи

| Категория | Примеры фичей |
|-----------|---------------|
| **User** | интересы (embeddings), демография, активность, сессия |
| **Item** | категория, источник, embedding текста, темы, популярность |
| **Context** | время, устройство, гео, время суток |
| **Interaction** | CTR, dwell time, scroll depth, shares, реакции |
| **Cross** | user-item similarity, прошлые взаимодействия |

### Выбор модели

- **Базовая:** LightGBM / XGBoost — интерпретируемость, стабильность, быстрый retrain
- **Гибрид:** Two-tower (DSSM) — user/item embeddings для candidate retrieval; затем LightGBM как ranker
- **Продвинутый:** Multi-head Transformer (перекрёстное внимание user–item) при достаточной инфраструктуре

### Offline vs Online обучение

| Режим | Роль | Частота |
|-------|------|---------|
| **Offline** | Основной обучающий пайплайн, полный retrain | 1–7 дней |
| **Nearline** | Дополнительные агрегации, фичи за последние часы | 1–6 часов |
| **Online** | Обновление эмбеддингов / весов (если используется) | минуты |

---

## 4. Metrics & Monitoring

### ML-метрики

- **Quality:** NDCG@10, MAP, Precision@K, Recall@K
- **Engagement:** CTR, avg dwell time, scroll depth, shares
- **Diversity:** категориальное разнообразие, topic coverage

### Data Drift

- Распределения фичей (статистики, гистограммы) в продакшене vs обучающей выборке
- Алерты при значимом дрифте (PSI, KS и т.п.)

### Latency

- p50, p95, p99 inference
- Отдельные метрики для Feature Store и модели

### Дополнительно

- Prediction drift (распределение score)
- Модельная версия и A/B эксперименты (версия модели, стратегии)

---

## 5. Детализация архитектуры (текст)

Для визуализации можно использовать такой пошаговый поток:

1. **User Request** → API Gateway → проверка аутентификации
2. **Retrieval** → 1000+ кандидатов (индексы, collaborative filtering, правила)
3. **Feature Fetch** → Online Feature Store (user + item + context)
4. **Scoring** → Inference Service (LightGBM / NN) → scores для кандидатов
5. **Re-ranking** → Diversity, freshness, бизнес-правила
6. **Response** → Top-N новостей
7. **Async** → событие показа в Kafka → Feature Store и Training Pipeline
