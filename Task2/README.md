# Task 2 — Динамическое масштабирование (HPA)

## Состав

| Файл | Назначение |
|------|------------|
| `deployment.yaml` | Развёртывание тестового приложения `scaletestapp`, 1 реплика, memory limit 30Mi, request 20Mi |
| `service.yaml` | NodePort-сервис на порту 8080 |
| `hpa.yaml` | HPA по утилизации памяти, target 80%, min 1, max 10 |
| `locustfile.py` | Сценарий нагрузочного теста |
| `logs/` | Подтверждение работы автоскейлинга (`hpa-events.log`, `run-summary.txt`) |

## Параметры решения

- **Образ**: `ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993` (digest из задания, тег `sha256-...sig` в `task.md` указывает на cosign-сигнатуру; для запуска используется сам образ через digest).
- **memory.request = 20Mi** выбран намеренно меньше limit-а: HPA по `Utilization` считает процент относительно `requests`, поэтому 80% от 20Mi = 16Mi триггерят scale-up до того, как под упрётся в limit 30Mi и получит OOM.
- **scaleUp без stabilizationWindow** и **scaleDown 5 минут** — быстрая реакция на пик и аккуратное сворачивание после спада.
- В probes используется `GET /` (это валидный эндпоинт приложения, возвращающий ID пода).

## Воспроизведение

```bash
# 1. Кластер и метрики
minikube start --kubernetes-version=v1.28.3   # на свежих 1.34 apiserver не поднимался под Apple Silicon
minikube addons enable metrics-server

# 2. Применение манифестов
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

# 3. Проверка готовности
kubectl get pods -l app=scaletestapp -w     # ждём Ready
kubectl get hpa scaletestapp                  # TARGETS должен показать %, а не <unknown>

# 4. Доступ к приложению
# minikube service ... под docker-driver на macOS блокируется тоннелем,
# поэтому используем port-forward:
kubectl port-forward service/scaletestapp 18080:8080 &
curl http://127.0.0.1:18080/                  # должен вернуть "Идентификатор пода: ..."

# 5. Нагрузочный тест (UI-режим)
pip install locust
locust -f locustfile.py --host=http://127.0.0.1:18080
# Web UI: http://localhost:8089 — выставить ~200 users, spawn rate 20.

# 5a. Альтернатива — headless (как в этом прогоне):
locust -f locustfile.py --host=http://127.0.0.1:18080 \
       --headless -u 200 -r 20 -t 4m \
       --csv=/tmp/locust-run --only-summary

# 6. Наблюдение
kubectl get hpa scaletestapp -w               # отдельный терминал
kubectl get pods -l app=scaletestapp -w       # отдельный терминал
minikube dashboard                             # GUI
```

## Apple Silicon: воркэраунд для образа

Образ `ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3...` опубликован **только под `linux/amd64`**. На arm64-хосте kubelet падает с `no matching manifest for linux/arm64/v8`. Решение — вытащить образ через эмуляцию Docker Desktop и подгрузить его в minikube:

```bash
# 1. Тянем amd64-вариант на хост через Rosetta/QEMU
docker pull --platform=linux/amd64 \
  ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993

# 2. Перетегируем для удобства
docker tag ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993 \
           scaletestapp:local-amd64

# 3. Пушим образ внутрь minikube-ноды (containerd подхватит локально)
minikube image load scaletestapp:local-amd64

# 4. Переключаем deployment на локальный образ + IfNotPresent
kubectl set image deployment/scaletestapp scaletestapp=scaletestapp:local-amd64
kubectl patch deployment scaletestapp --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/imagePullPolicy","value":"IfNotPresent"}]'
```

В Docker Desktop должна быть включена опция **Settings → General → Use Rosetta for x86_64/amd64 emulation** — без неё amd64-бинарник не запустится даже с уже подгруженным образом.

На amd64-хостах эти шаги не нужны — `deployment.yaml` сразу тянет образ по digest.

## Скриншоты и логи

В `logs/` лежат подтверждения работы автоскейлинга из реального прогона:

- `hpa-events.log` — финальное состояние HPA (`104%/80%, REPLICAS=10/10`), события `SuccessfulRescale`, `top pod` по 10 репликам.
- `run-summary.txt` — таймлайн скейла (`1 → 5 → 10`) и сводка locust (15 829 запросов, 0 ошибок, p95 = 10 мс, RPS = 66).
