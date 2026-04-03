# Отчет по лабораторной работе: ConfigMap, Secret, PersistentVolume в Kubernetes

## 1. Чему научился

В ходе выполнения лабораторной работы освоены следующие практические навыки работы с Kubernetes:

### Работа с ConfigMap
- **Создание ConfigMap из литералов**: использование команды `kubectl create configmap` с параметром `--from-literal` для передачи нескольких пар "ключ-значение" (APP_ENV, LOG_LEVEL, MAX_CONNECTIONS).
- **Просмотр ConfigMap**: применение команд `kubectl get configmap -o yaml` и `kubectl describe configmap` для детального анализа созданных конфигураций.
- **Три способа передачи ConfigMap в под**:
  1. `envFrom` — загрузка всех ключей ConfigMap как переменных окружения.
  2. `configMapKeyRef` — передача конкретного ключа под заданным именем переменной.
  3. Монтирование как файла — подключение конфигурации через `volumeMounts` и `volumes` с указанием имени ConfigMap.
- **Создание ConfigMap из файла**: использование `--from-file` для создания конфигурации на основе содержимого файла (например, nginx.conf).

### Работа с Secret
- **Создание Secret**: применение `kubectl create secret generic` с параметрами `--from-literal` для хранения чувствительных данных (логин и пароль).
- **Понимание кодировки Base64**: анализ вывода `kubectl get secret -o yaml` показал, что данные хранятся в кодировке Base64, а не в зашифрованном виде.
- **Декодирование Base64**: использование команды `echo "U3VwZXJTZWNyZXQxMjM=" | base64 -d` для получения исходного значения.
- **Передача Secret в под**: через `secretKeyRef` в секции `env` контейнера.
- **Осознание ограничений безопасности**: Secret по умолчанию не зашифрован и хранится в etcd в кодированном виде, что не является полноценным шифрованием.

### Работа с PersistentVolume
- **Создание PVC (PersistentVolumeClaim)**: определение манифеста с указанием accessModes (ReadWriteOnce), storageClassName и запроса storage (1Gi).
- **Автоматическое создание PV**: после применения манифеста Kubernetes автоматически связал PVC с подходящим PersistentVolume (проверка через `kubectl get pv`).
- **Развертывание PostgreSQL**: создание Deployment, Secret для переменных окружения БД, Service и PVC для хранения данных.
- **Проверка сохранности данных**:
  - Создание таблицы и вставка строки в БД.
  - Удаление пода PostgreSQL.
  - Автоматическое пересоздание пода Deployment'ом.
  - Подтверждение, что данные сохранились (SELECT вывел созданную ранее запись).
- **Использование envFrom для Secret**: загрузка всех переменных из Secret (POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD) одной строкой.

### Общие навыки
- Чтение логов пода (`kubectl logs`).
- Фильтрация подов по меткам (`-l app=postgres`).
- Выполнение команд внутри контейнера (`kubectl exec -it`).
- Наблюдение за состоянием подов в реальном времени (`kubectl get pods -w`).

## 2. Проблемы и как решены

### Проблема: Ошибка доступа к etcd при попытке просмотра Secret напрямую

**Ситуация**: При выполнении команды для прямого чтения Secret из etcd:
```bash
kubectl exec -n kube-system etcd-minikube -- \
    etcdctl get /registry/secrets/default/db-credentials --print-value-only | hexdump -C