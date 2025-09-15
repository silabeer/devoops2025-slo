# 📊 Slonik Recording Rules & YAML Contract

## 🎯 Обзор системы

**Slonik** - это система мониторинга SLO (Service Level Objectives), которая автоматически генерирует Prometheus recording rules для расчета доступности, error budget и burn rate в реальном времени.

### 🏗️ Архитектура системы

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   YAML Config   │───▶│  Slonik Engine   │───▶│ Recording Rules │
│                 │    │                  │    │                 │
│ • Services      │    │ • Parses YAML    │    │ • Events SLO    │
│ • SLOs          │    │ • Validates      │    │ • Raw SLO       │
│ • Objectives    │    │ • Generates      │    │ • Composite SLO │
│ • Targets       │    │ • Optimizes      │    │ • Maintenance   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                ▼
                       ┌──────────────────┐
                       │   VictoriaMetrics│
                       │   /Prometheus    │
                       │                  │
                       │ • Executes rules │
                       │ • Stores metrics │
                       │ • Provides data  │
                       └──────────────────┘
                                ▼
                       ┌──────────────────┐
                       │ Grafana/Alerts  │
                       │                  │
                       │ • Dashboards     │
                       │ • Alerts         │
                       │ • Monitoring     │
                       └──────────────────┘
```

## 📋 YAML Контракт

### 🔧 Основная структура

```yaml
apiVersion: vk/v1alpha        # Версия API
kind: Service|SLO             # Тип ресурса
metadata:
  name: service-name          # Уникальное имя
  productId: PRM-12345        # ID продукта
spec:
  # Конфигурация зависит от kind
```

### 🏢 Service Definition

```yaml
apiVersion: vk/v1alpha
kind: Service
metadata:
  name: payment-api           # Имя сервиса
  productId: PRM-12345        # Продуктовый ID
spec:
  description: "Payment processing API"  # Описание сервиса
```

### 🎯 SLO Types

#### 1. Events-based SLO (на основе счетчиков)

```yaml
apiVersion: vk/v1alpha
kind: SLO
metadata:
  name: payment-availability
  productId: PRM-12345
spec:
  service: payment-api          # Ссылка на сервис
  description: "Payment API availability SLO"
  objectives:
    - name: availability        # Название objective
      target: 99.9             # Целевое значение (%)
      op: gt                   # Оператор сравнения
      value: percent           # Единица измерения
      events:                  # Тип: events-based
        query:
          error: |             # Query для подсчета ошибок
            sum(rate(http_requests_total{
              service="payment-api",
              status=~"5.."
            }[1m]))
          total: |             # Query для подсчета всех запросов
            sum(rate(http_requests_total{
              service="payment-api"
            }[1m]))
  alertPolicies:               # Настройки алертов
    noData:
      labels:
        team: payments
      alertAfter: 15m
    sloViolation:
      labels:
        severity: critical
      alertAfter: 5m
```

#### 2. Raw SLO (на основе прямых метрик)

```yaml
apiVersion: vk/v1alpha
kind: SLO
metadata:
  name: payment-latency
  productId: PRM-12345
spec:
  service: payment-api
  objectives:
    - name: latency
      target: 0.5              # 500ms
      op: lt                   # less than
      value: s                 # секунды
      raw:                     # Тип: raw query
        query: |               # Прямой Prometheus query
          histogram_quantile(0.95, 
            sum by (le) (
              rate(http_request_duration_seconds_bucket{
                service="payment-api"
              }[1m])
            )
          )
    - name: memory-usage
      target: 80               # 80%
      op: lt
      value: percent
      raw:
        query: |
          (memory_usage_bytes{service="payment-api"} / 
           memory_limit_bytes{service="payment-api"}) * 100
```

#### 3. Composite SLO (составные SLO)

```yaml
apiVersion: vk/v1alpha
kind: SLO
metadata:
  name: e-commerce-platform
  productId: PRM-54321
spec:
  service: e-commerce
  objectives:
    - name: overall-availability
      target: 99.5             # Общий target
      composite:               # Тип: composite
        maxDelay: 30m          # Максимальная задержка данных
        components:
          objectives:          # Список компонентов
            - service: payment-api
              productId: PRM-12345
              slo: payment-availability
              objective: availability
              weight: 40       # Вес компонента (40%)
              whenDelayed: CountAsGood
            - service: user-service
              productId: PRM-12346
              slo: user-availability
              objective: availability  
              weight: 35       # 35%
              whenDelayed: CountAsBad
            - service: catalog-service
              productId: PRM-12347
              slo: catalog-availability
              objective: availability
              weight: 25       # 25%
              whenDelayed: CountAsGood
```


## 🧮 Recording Rules: Математические формулы

### 📐 Базовые принципы

**Все расчеты основаны на downtime-подходе для максимальной точности:**

#### Временные константы:
```go
const (
    SECONDS_IN_1D  = 86400    // 24 * 60 * 60
    SECONDS_IN_7D  = 604800   // 7 * 24 * 60 * 60  
    SECONDS_IN_30D = 2592000  // 30 * 24 * 60 * 60
    
    MINUTES_IN_1D  = 1440     // 24 * 60
    MINUTES_IN_7D  = 10080    // 7 * 24 * 60
    MINUTES_IN_30D = 43200    // 30 * 24 * 60
)
```

#### Фундаментальные формулы:
```promql
# 1. Downtime (время простоя в секундах)
slo:downtime:{window} = sum_over_time((indicator != bool 1)[{window}:1m]) * 60

# 2. Availability (доступность в процентах)
slo:availability:{window} = 100 * (1 - slo:downtime:{window} / total_seconds)

# 3. Error Budget (оставшийся запас в процентах)
slo:error_budget:{window} = slo:availability:{window} - target

# 4. Burn Rate (скорость потребления)
slo:burn_rate:{window} = slo:downtime:{window} / allowed_downtime_seconds
```


## 🔢 Events-based SLO Rules

### 1. Primary Indicators

#### Events Query Rule
```yaml
- record: slo:events_query
  expr: |
    # Расчет error rate (отношение ошибок к общему количеству)
    sum(rate(http_requests_total{
      service="payment-api",
      status=~"5.."
    }[1m])) / 
    sum(rate(http_requests_total{
      service="payment-api"
    }[1m]))
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```

#### Events Indicator Rule  
```yaml
- record: slo:events
  expr: |
    # Boolean индикатор: 1 = success, 0 = failure
    # Success rate должна быть больше 99.9%
    (100 - slo:events_query{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } * 100) > bool 99.9
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```

### 2. Downtime Calculation

#### Downtime Rules (все временные окна)
```yaml
# 1 день
- record: slo:downtime:1d
  expr: |
    # Подсчет минут простоя за последние 24 часа
    sum_over_time(
      (min(slo:events{
        service="payment-api",
        slo="payment-availability",
        objective="availability"
      }) != bool 1)[1d:1m]
    ) * 60  # Конвертация в секунды
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# 7 дней
- record: slo:downtime:7d
  expr: |
    sum_over_time(
      (min(slo:events{
        service="payment-api",
        slo="payment-availability",
        objective="availability"
      }) != bool 1)[7d:1m]
    ) * 60
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# 30 дней
- record: slo:downtime:30d
  expr: |
    sum_over_time(
      (min(slo:events{
        service="payment-api",
        slo="payment-availability",
        objective="availability"
      }) != bool 1)[30d:1m]
    ) * 60
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```

### 3. Availability Calculation

```yaml
# Availability за 1 день
- record: slo:availability:1d
  expr: |
    # 100% минус процент простоя от общего времени
    100 * (1 - slo:downtime:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } / 86400)  # 86400 секунд в дне
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Availability за 7 дней  
- record: slo:availability:7d
  expr: |
    100 * (1 - slo:downtime:7d{
      service="payment-api",
      slo="payment-availability", 
      objective="availability"
    } / 604800)  # 604800 секунд в неделе
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Availability за 30 дней
- record: slo:availability:30d
  expr: |
    100 * (1 - slo:downtime:30d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } / 2592000)  # 2592000 секунд в 30 днях
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```

### 4. Error Budget & Burn Rate

```yaml
# Error Budget (остаток в процентах)
- record: slo:error_budget:1d
  expr: |
    # Текущая availability минус target
    slo:availability:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } - 99.9
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Burn Rate (скорость потребления)
- record: slo:burn_rate:1d
  expr: |
    # Фактический downtime / допустимый downtime
    # Допустимый downtime = (100-99.9)/100 * 86400 = 86.4 секунды
    slo:downtime:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"  
    } / 86.4
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Target Value
- record: slo:target
  expr: vector(99.9)
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```


## 🧪 Raw SLO Rules

### 1. Raw Query & Indicator

```yaml
# Raw Query Execution
- record: slo:raw_query  
  expr: |
    # Выполнение прямого Prometheus query
    histogram_quantile(0.95, 
      sum by (le) (
        rate(http_request_duration_seconds_bucket{
          service="payment-api"
        }[1m])
      )
    )
  labels:
    service: payment-api
    slo: payment-latency
    objective: latency
    product: PRM-12345
    type: raw
    generator_version: "2.1.0"

# Raw Boolean Indicator
- record: slo:raw
  expr: |
    # Сравнение с target: latency < 0.5 секунды
    slo:raw_query{
      service="payment-api",
      slo="payment-latency",
      objective="latency"
    } < bool 0.5
  labels:
    service: payment-api
    slo: payment-latency
    objective: latency  
    product: PRM-12345
    type: raw
    generator_version: "2.1.0"
```

### 2. Raw SLO использует те же downtime/availability формулы

**Отличие только в исходном индикаторе:** `slo:raw` вместо `slo:events`

```yaml
# Downtime для Raw SLO
- record: slo:downtime:1d
  expr: |
    sum_over_time(
      (min(slo:raw{
        service="payment-api",
        slo="payment-latency", 
        objective="latency"
      }) != bool 1)[1d:1m]
    ) * 60
  labels:
    service: payment-api
    slo: payment-latency
    objective: latency
    product: PRM-12345
    type: raw
    generator_version: "2.1.0"
```


## 🏗️ Composite SLO Rules

### 1. Weight Normalization

```yaml
# Нормализация весов компонентов
- record: slo:component_normalized_weight
  expr: |
    # Вес: payment-api = 40, user-service = 35, catalog = 25
    # Сумма = 100, нормализованные: 0.4, 0.35, 0.25
    label_replace(
      label_replace(
        label_replace(
          vector(0.4), "service", "payment-api", "", ""
        ) or
        vector(0.35), "service", "user-service", "", ""  
      ) or
      vector(0.25), "service", "catalog-service", "", ""
    )
  labels:
    composite_service: e-commerce
    composite_slo: e-commerce-platform
    generator_version: "2.1.0"
```

### 2. Weighted Downtime Calculation

```yaml
# Взвешенный downtime за 1 день
- record: slo:downtime_weighted:1d
  expr: |
    # Сумма взвешенных простоев всех компонентов
    (slo:downtime:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } * 0.4) +
    ignoring(slo, objective, type, service)
    (slo:downtime:1d{
      service="user-service", 
      slo="user-availability",
      objective="availability"
    } * 0.35) +
    ignoring(slo, objective, type, service)
    (slo:downtime:1d{
      service="catalog-service",
      slo="catalog-availability", 
      objective="availability"
    } * 0.25)
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"

# Аналогично для 7d и 30d
- record: slo:downtime_weighted:7d
  expr: |
    (slo:downtime:7d{service="payment-api",...} * 0.4) +
    ignoring(slo, objective, type, service)
    (slo:downtime:7d{service="user-service",...} * 0.35) +
    ignoring(slo, objective, type, service) 
    (slo:downtime:7d{service="catalog-service",...} * 0.25)
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"

- record: slo:downtime_weighted:30d
  expr: |
    (slo:downtime:30d{service="payment-api",...} * 0.4) +
    ignoring(slo, objective, type, service)
    (slo:downtime:30d{service="user-service",...} * 0.35) +
    ignoring(slo, objective, type, service)
    (slo:downtime:30d{service="catalog-service",...} * 0.25)
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"
```

### 3. Composite Availability

```yaml
# Availability через взвешенный downtime
- record: slo:availability:1d
  expr: |
    100 * (1 - slo:downtime_weighted:1d{
      service="e-commerce",
      slo="e-commerce-platform",
      objective="overall-availability"
    } / 86400)
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"
```

### 4. Composite Error Budget & Burn Rate

```yaml
# Error Budget для Composite SLO
- record: slo:error_budget:1d
  expr: |
    # Доступность минус target (99.5%)
    slo:availability:1d{
      service="e-commerce",
      slo="e-commerce-platform", 
      objective="overall-availability"
    } - 99.5
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"

# Burn Rate для Composite SLO
- record: slo:burn_rate:1d
  expr: |
    # Фактический weighted downtime / допустимый downtime
    # Допустимый = (100-99.5)/100 * 86400 = 432 секунды (7.2 минуты)
    slo:downtime_weighted:1d{
      service="e-commerce",
      slo="e-commerce-platform",
      objective="overall-availability" 
    } / 432
  labels:
    service: e-commerce
    slo: e-commerce-platform
    objective: overall-availability
    product: PRM-54321
    type: composite
    generator_version: "2.1.0"
```

## 🔧 Maintenance Mode Rules

### 1. Maintenance Window Indicators

```yaml
# Активное окно обслуживания
- record: slo:maintenance_window_active
  expr: |
    # Проверка что текущее время находится в окне обслуживания
    (
      scalar(time()) >= 1704067200 and    # start_timestamp
      scalar(time()) <= 1704070800 and    # end_timestamp  
      vector(1)
    ) * 1
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    maintenance_id: "123"
    maintenance_type: "planned_upgrade"
    exclude_downtime: "true"
    generator_version: "2.1.0"

# Флаг исключения простоя
- record: slo:maintenance_exclude_downtime
  expr: vector(1)  # 1 = исключать простой из расчетов
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    maintenance_id: "123"
    generator_version: "2.1.0"

# Временные метки
- record: slo:maintenance_start_timestamp
  expr: vector(1704067200)  # Unix timestamp начала
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    maintenance_id: "123"
    generator_version: "2.1.0"

- record: slo:maintenance_end_timestamp  
  expr: vector(1704070800)  # Unix timestamp окончания
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    maintenance_id: "123"
    generator_version: "2.1.0"
```

### 2. Maintenance-Adjusted Downtime

```yaml
# Скорректированный простой с учетом maintenance
- record: slo:downtime_maintenance_adjusted:1d
  expr: |
    # Если НЕТ активного maintenance - используем обычный downtime
    (slo:downtime:1d{
      service="payment-api",
      slo="payment-availability", 
      objective="availability"
    } unless on() slo:maintenance_window_active{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    })
    or
    # Если ЕСТЬ активное maintenance - вычитаем время maintenance
    (
      slo:downtime:1d{
        service="payment-api", 
        slo="payment-availability",
        objective="availability"
      } - 
      sum_over_time(
        (slo:maintenance_window_active{
          service="payment-api",
          slo="payment-availability",
          objective="availability"
        } == 1)[1d:1m]
      ) * 60  # Время maintenance в секундах
      and on() slo:maintenance_window_active{
        service="payment-api",
        slo="payment-availability", 
        objective="availability"
      }
    )
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"
```

### 3. Maintenance-Adjusted Metrics

```yaml
# Availability с учетом maintenance
- record: slo:availability:1d
  expr: |
    100 * (1 - slo:downtime_maintenance_adjusted:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } / 86400)
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability  
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Error Budget с учетом maintenance
- record: slo:error_budget:1d
  expr: |
    # Используем скорректированную availability
    slo:availability:1d{
      service="payment-api", 
      slo="payment-availability",
      objective="availability"
    } - 99.9
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345
    type: events
    generator_version: "2.1.0"

# Burn Rate с учетом maintenance
- record: slo:burn_rate:1d
  expr: |
    # Используем скорректированный downtime
    slo:downtime_maintenance_adjusted:1d{
      service="payment-api",
      slo="payment-availability",
      objective="availability"
    } / 86.4
  labels:
    service: payment-api
    slo: payment-availability
    objective: availability
    product: PRM-12345 
    type: events
    generator_version: "2.1.0"
```


## 📊 Практические примеры расчетов

### Пример 1: Simple Events SLO

**Конфигурация:**
- Service: payment-api
- Target: 99.9% availability
- Период: 1 день (86400 секунд)
- Фактический простой: 300 секунд (5 минут)

**Расчеты:**

```promql
# 1. Downtime
slo:downtime:1d = 300 секунд

# 2. Availability
slo:availability:1d = 100 * (1 - 300/86400) = 99.65%

# 3. Error Budget
slo:error_budget:1d = 99.65 - 99.9 = -0.25% (ПРЕВЫШЕН!)

# 4. Burn Rate
allowed_downtime = (100-99.9)/100 * 86400 = 86.4 секунды
slo:burn_rate:1d = 300 / 86.4 = 3.47x (критический уровень)
```

### Пример 2: Composite SLO

**Конфигурация:**
- Service: e-commerce platform  
- Target: 99.5%
- Компоненты:
  - Payment API (40%): 120 сек простоя
  - User Service (35%): 180 сек простоя
  - Catalog (25%): 60 сек простоя

**Расчеты:**

```promql
# 1. Нормализованные веса
w1 = 40/(40+35+25) = 0.4
w2 = 35/100 = 0.35
w3 = 25/100 = 0.25

# 2. Weighted Downtime
slo:downtime_weighted:1d = (120*0.4) + (180*0.35) + (60*0.25)
                         = 48 + 63 + 15 = 126 секунд

# 3. Composite Availability
slo:availability:1d = 100 * (1 - 126/86400) = 99.85%

# 4. Error Budget
slo:error_budget:1d = 99.85 - 99.5 = 0.35% (в норме)

# 5. Burn Rate
allowed_downtime = (100-99.5)/100 * 86400 = 432 секунды
slo:burn_rate:1d = 126 / 432 = 0.29x (отлично)
```

### Пример 3: Maintenance Mode

**Конфигурация:**
- Service: payment-api
- Target: 99.9%
- Фактический простой: 600 секунд
- Maintenance окно: 300 секунд (простой во время maintenance: 200 сек)

**Расчеты:**

```promql
# 1. Обычный downtime
slo:downtime:1d = 600 секунд

# 2. Скорректированный downtime  
slo:downtime_maintenance_adjusted:1d = 600 - 200 = 400 секунд
# (исключили простой во время maintenance)

# 3. Availability с maintenance
slo:availability:1d = 100 * (1 - 400/86400) = 99.54%

# 4. Error Budget
slo:error_budget:1d = 99.54 - 99.9 = -0.36%
# БЕЗ maintenance было бы: (600/86400)*100 - 99.9 = -0.69%
# Улучшение на 0.33%!
```


### ⚡ Оптимизации

**1. Временные окна:**
```promql
# Используются стандартные окна для кэширования
[1d:1m]   # 1 день с разрешением 1 минута
[7d:1m]   # 7 дней с разрешением 1 минута  
[30d:1m]  # 30 дней с разрешением 1 минута
```

**2. Нормализация весов:**
```go
// Веса нормализуются один раз при генерации
totalWeight := sum(allWeights)
normalizedWeight := weight / totalWeight
```

**3. Label оптимизация:**
```yaml
# Все rules имеют консистентные labels для группировки
labels:
  service: service-name
  slo: slo-name  
  objective: objective-name
  product: product-id
  type: events|raw|composite
  generator_version: "2.1.0"
```

## 🔍 Monitoring & Querying

### 📊 Основные метрики для мониторинга

```promql
# Текущая доступность всех SLO
slo:availability:1d

# SLO ниже target
slo:availability:1d < on(service,slo,objective) slo:target

# Критически низкий error budget
slo:error_budget:1d < 0

# Высокий burn rate
slo:burn_rate:1d > 6

# Composite SLO доступность
slo:availability:1d{type="composite"}

# Maintenance окна
slo:maintenance_window_active == 1
```



## 📋 Recording Rules Summary

### 📊 Полный список генерируемых правил

| Rule Name | Назначение | Применимость | Временные окна | Единицы |
|-----------|------------|--------------|----------------|---------|
| `slo:events_query` | Error rate calculation | Events SLO | - | ratio (0-1) |  
| `slo:events` | Success/failure indicator | Events SLO | - | 0 или 1 |
| `slo:raw_query` | Raw metric execution | Raw SLO | - | metric value |
| `slo:raw` | Raw boolean indicator | Raw SLO | - | 0 или 1 |
| `slo:downtime:{window}` | Downtime calculation | All SLO | 1d, 7d, 30d | секунды |
| `slo:downtime_weighted:{window}` | Weighted downtime | Composite SLO | 1d, 7d, 30d | секунды |
| `slo:availability:{window}` | Availability percentage | All SLO | 1d, 7d, 30d | проценты |
| `slo:error_budget:{window}` | Error budget remaining | All SLO | 1d, 7d, 30d | проценты |
| `slo:burn_rate:{window}` | Burn rate calculation | All SLO | 1d, 7d, 30d | множитель |
| `slo:target` | Target SLO value | All SLO | - | проценты |
| `slo:maintenance_window_active` | Maintenance indicator | All SLO | - | 0 или 1 |
| `slo:maintenance_exclude_downtime` | Exclude downtime flag | Maintenance SLO | - | 0 или 1 |
| `slo:downtime_maintenance_adjusted:{window}` | Adjusted downtime | Maintenance SLO | 1d, 7d, 30d | секунды |



