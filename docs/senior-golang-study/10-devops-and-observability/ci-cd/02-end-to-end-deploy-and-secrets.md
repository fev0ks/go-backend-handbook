# Сквозной деплой: от коммита до секрета в процессе

## Содержание

- [Какую задачу решает статья](#какую-задачу-решает-статья)
- [Ментальная модель: два пути, которые встречаются в Pod](#ментальная-модель-два-пути-которые-встречаются-в-pod)
- [Секреты пайплайна и секреты приложения](#секреты-пайплайна-и-секреты-приложения)
- [Сквозной пример: исходные данные](#сквозной-пример-исходные-данные)
- [Шаг 0. Однократная настройка](#шаг-0-однократная-настройка)
- [Шаг 1. CI: тесты, сборка и push образа](#шаг-1-ci-тесты-сборка-и-push-образа)
- [Шаг 2. CD: деплой через helm upgrade](#шаг-2-cd-деплой-через-helm-upgrade)
- [Шаг 3. Что лежит в chart](#шаг-3-что-лежит-в-chart)
- [Шаг 4. Runtime: как значение доходит до процесса](#шаг-4-runtime-как-значение-доходит-до-процесса)
- [Шаг 5. Go-сервис читает конфигурацию](#шаг-5-go-сервис-читает-конфигурацию)
- [Хронология одного деплоя](#хронология-одного-деплоя)
- [Вариант GitOps: CI не ходит в кластер](#вариант-gitops-ci-не-ходит-в-кластер)
- [Где может жить секрет приложения: сравнение](#где-может-жить-секрет-приложения-сравнение)
- [Окружения: один образ, разные секреты](#окружения-один-образ-разные-секреты)
- [Ротация пароля без простоя](#ротация-пароля-без-простоя)
- [Миграции базы данных и секреты](#миграции-базы-данных-и-секреты)
- [Диагностика: где порвалась цепочка](#диагностика-где-порвалась-цепочка)
- [Типичные ошибки](#типичные-ошибки)
- [Interview-ready answer](#interview-ready-answer)
- [Официальные источники](#официальные-источники)

Статья собирает в одну цепочку то, что по отдельности разобрано в соседних материалах: пайплайн, реестр образов, Helm, Kubernetes `Secret`, внешнее хранилище секретов и загрузку конфигурации в Go. Детали каждого звена остаются в профильных статьях, здесь — как звенья соединяются и кто на каком шаге что видит.

---

## Какую задачу решает статья

Отдельные механизмы обычно понятны: в GitHub есть `secrets.*`, в Kubernetes есть объект `Secret`, Go читает `os.Getenv`. Непонимание появляется на стыках:

- если пароль от базы лежит в GitHub Secrets, как он оказывается в Pod;
- если он лежит в облачном хранилище секретов, зачем тогда секреты в GitHub;
- кто вообще создаёт объект `Secret` в кластере — пайплайн, Helm или кто-то ещё;
- почему staging не может случайно прочитать пароль production;
- что должно произойти, чтобы работающий сервис увидел новый пароль.

На каждый из этих вопросов отвечает одна и та же таблица: для каждого значения указано, где оно хранится, кто его читает, в какой момент и с какими правами. Статья строит такую таблицу для конкретного сервиса и проходит по ней шаг за шагом.

---

## Ментальная модель: два пути, которые встречаются в Pod

Код и секреты приложения идут в Pod разными путями и встречаются только в момент запуска контейнера.

```mermaid
flowchart LR
    subgraph code["Путь кода: каждый коммит"]
        direction LR
        Git["Git<br/>код + chart"] --> CI["CI<br/>тесты и сборка"]
        CI --> Reg["Реестр образов<br/>образ по digest"]
        Reg --> CD["CD<br/>helm upgrade"]
    end

    subgraph sec["Путь секрета: при создании и ротации"]
        direction LR
        SM["Secret Manager<br/>значение пароля"] --> ESO["External Secrets<br/>Operator в кластере"]
        ESO --> KS["Kubernetes Secret<br/>orders-api-runtime"]
    end

    CD --> Pod["Pod<br/>образ + env"]
    KS --> Pod
```

**Путь кода** запускается на каждый коммит. Пайплайн тестирует код, собирает образ, кладёт его в реестр и говорит кластеру: «запусти вот этот образ с вот этой конфигурацией». В манифесте есть ссылка на секрет по имени, но нет самого значения.

**Путь секрета** запускается редко: при создании пароля и при его ротации. Значение живёт во внешнем хранилище, контроллер в кластере копирует его в объект `Secret`, а `kubelet` передаёт его контейнеру при запуске.

Из модели следует главное свойство: пайплайну, который собирает и деплоит код, пароль от базы знать не нужно. Он передаёт в кластер только имя секрета, а значение кластер берёт сам. Если пароль утечёт из логов CI, значит, в какой-то момент эти два пути были соединены без необходимости.

---

## Секреты пайплайна и секреты приложения

В CI/CD есть два разных класса секретов, и путаница между ними — основная причина непонимания всей схемы.

| | Секрет пайплайна | Секрет приложения |
| --- | --- | --- |
| Кому нужен | самому CI/CD: собрать, опубликовать, задеплоить | работающему сервису |
| Примеры | доступ к реестру образов, к облаку, к кластеру, к deploy-репозиторию | пароль от БД, API-ключ платёжного провайдера, ключ подписи JWT |
| Когда используется | во время выполнения job, минуты | всё время работы процесса, дни и месяцы |
| Где хранится | GitHub/GitLab secrets или вообще нигде (OIDC) | внешнее хранилище секретов, Vault, зашифрованный файл в Git |
| Лучший вариант | короткоживущий токен через OIDC, долгоживущих ключей нет | значение не проходит через CI вообще |

**OIDC** (OpenID Connect) здесь означает обмен удостоверения job на временный облачный токен: CI получает от GitHub подписанный JWT с полями «репозиторий, ветка, environment», облако проверяет подпись и выдаёт токен доступа примерно на час. Долгоживущего ключа, который можно украсть из настроек репозитория, при этом нет. Механика подробно разобрана в [статье про secrets и OIDC в GitHub Actions](./github-actions/05-secrets-and-oidc.md).

Кроме секретов, в цепочке участвует обычная конфигурация: адрес базы, уровень логирования, имя кластера. Она не секретна, её можно держать в Git и показывать в логах. В GitHub для неё есть `vars.*`, в Kubernetes — `ConfigMap`.

---

## Сквозной пример: исходные данные

Сервис `orders-api` на Go ходит в PostgreSQL. Инфраструктура:

- код и chart лежат в репозитории `acme/orders-api`, пайплайн — GitHub Actions;
- образы хранятся в Google Artifact Registry;
- сервис работает в GKE, по одному кластеру на окружение;
- каждое окружение живёт в отдельном GCP-проекте: `acme-orders-staging` и `acme-orders-prod`;
- пароль от базы хранится в Google Secret Manager, в кластер его приносит External Secrets Operator (ESO).

Выбор GCP не принципиален: на AWS роли занимают ECR, EKS, AWS Secrets Manager и IAM-роль для GitHub через `AssumeRoleWithWebIdentity`, модель остаётся той же. В GitLab CI место `secrets`/`vars` занимают protected и masked variables, environments работают так же, а OIDC JWT выдаётся через `id_tokens` — см. [статью про secrets и environments в GitLab CI](./gitlab-ci/05-secrets-and-environments.md).

### Инвентарь значений

Эта таблица — центральная часть статьи. Всё остальное объясняет, как работает каждая её строка.

| Значение | Класс | Где хранится | Кто читает | Когда |
| --- | --- | --- | --- | --- |
| `GCP_WIF_PROVIDER`, `GCP_CI_BUILDER_SA` | конфигурация пайплайна | `vars` репозитория | job сборки | каждый запуск |
| `GCP_DEPLOYER_SA`, `GKE_CLUSTER` | конфигурация пайплайна | `vars` environment `production` | job деплоя | каждый деплой |
| токен доступа к Artifact Registry | секрет пайплайна | нигде, выдаётся через OIDC | job сборки | ~1 час после выдачи |
| токен доступа к GKE | секрет пайплайна | нигде, выдаётся через OIDC | job деплоя | ~1 час после выдачи |
| `DB_ADDR`, `DB_NAME`, `DB_USER`, `LOG_LEVEL` | конфигурация приложения | `deploy/values-prod.yaml` в Git | Helm → `ConfigMap` → env | при запуске контейнера |
| `DB_PASSWORD` | секрет приложения | Secret Manager в `acme-orders-prod` | ESO → `Secret` → env | при запуске контейнера |

В GitHub Secrets в этом примере не лежит ни одного значения. Это не обязательное условие, а следствие двух решений: доступ к облаку идёт через OIDC, а секрет приложения не проходит через CI.

### Участники и их права

Каждый шаг выполняет своя учётная запись с минимальными правами. Путаница здесь порождает половину ошибок `permission denied` в пайплайне.

| Кто | Удостоверение | Что может |
| --- | --- | --- |
| job сборки | `ci-builder@acme-artifacts` через OIDC | писать в реестр образов |
| job деплоя | `ci-deployer@acme-orders-prod` через OIDC | получить доступ к кластеру; в Kubernetes — менять объекты в namespace `orders` |
| узел GKE | сервисный аккаунт узла | читать образы из реестра (`image pull`) |
| External Secrets Operator | свой Kubernetes ServiceAccount, связанный с Google SA через Workload Identity | читать конкретные секреты в Secret Manager, создавать `Secret` в кластере |
| Pod `orders-api` | ServiceAccount `orders-api` | ничего не читает из Secret Manager: значение он получает от `kubelet` |

Образ из реестра скачивает не пайплайн и не Helm, а узел кластера. Поэтому ошибка `ImagePullBackOff` чинится правами узла, а не правами CI.

---

## Шаг 0. Однократная настройка

Часть работы выполняется один раз при заведении сервиса, а не в каждом пайплайне. Обычно это Terraform платформенной команды, но для понимания проще посмотреть на действия по отдельности.

**Доверие между GitHub и GCP.** В GCP создаётся Workload Identity Pool с провайдером `https://token.actions.githubusercontent.com`. Сервисному аккаунту `ci-deployer` разрешают выдавать токены только тем job, у которых в JWT стоит нужный `sub`:

```text
principal://iam.googleapis.com/projects/<номер-проекта>/locations/global/
    workloadIdentityPools/github-pool/subject/repo:acme/orders-api:environment:production
```

Поле `sub` GitHub формирует сам. Для job с `environment: production` оно равно `repo:acme/orders-api:environment:production`. Job без этого environment, например из pull request, получит JWT с другим `sub`, и GCP откажет ему в токене деплоера. Команды настройки приведены в [статье про OIDC в GitHub Actions](./github-actions/05-secrets-and-oidc.md).

**Значение пароля в Secret Manager.** Пароль создаёт человек или автоматизация, у которой есть доступ к базе:

```bash
gcloud secrets create orders-api-db-password \
    --project=acme-orders-prod \
    --replication-policy=automatic

# значение идёт через stdin, а не аргументом командной строки,
# чтобы не попасть в историю shell и в список процессов
printf '%s' "$NEW_PASSWORD" | gcloud secrets versions add orders-api-db-password \
    --project=acme-orders-prod \
    --data-file=-
```

Если это делает Terraform, значение секрета окажется в его state. Поэтому Terraform часто создаёт только сам объект секрета и права на него, а значение добавляется отдельно.

**ESO и источник секретов в кластере.** В каждом кластере установлен External Secrets Operator и объект `ClusterSecretStore` с именем `gcp-secret-manager`, который смотрит в GCP-проект своего окружения. Пример манифеста — в [статье про Kubernetes Secrets и внешние хранилища](../../11-security/secrets-management/04-kubernetes-secrets-and-external-managers.md). Google SA оператора получает роль `roles/secretmanager.secretAccessor` только на нужные секреты, а не на весь проект.

**Права деплоера в кластере.** В GKE достаточно IAM-роли `roles/container.clusterViewer`, чтобы получить адрес и сертификат кластера. Права на объекты выдаёт Kubernetes RBAC, где Google SA указывается как пользователь:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer
  namespace: orders
subjects:
  - kind: User
    name: ci-deployer@acme-orders-prod.iam.gserviceaccount.com
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

Встроенная роль `edit` не даёт создавать `Role` и `RoleBinding`, но даёт читать `Secret` в своём namespace. Отнять у деплоера чтение `Secret` при работе через Helm сложно: Helm хранит данные релиза в объектах `Secret`, и без прав на них `helm upgrade` не работает. Если это требование важно, Helm переключают на хранение релизов в `ConfigMap` (`HELM_DRIVER=configmap`) или переходят на GitOps, где CI не ходит в кластер вовсе.

**Environment в GitHub.** В настройках репозитория создаётся environment `production` с обязательным подтверждением (`required reviewers`) и ограничением на ветку `main`. В нём хранятся переменные `GCP_DEPLOYER_SA` и `GKE_CLUSTER`.

---

## Шаг 1. CI: тесты, сборка и push образа

```yaml
name: orders-api

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write        # разрешить job запросить OIDC JWT у GitHub

env:
  IMAGE: europe-west4-docker.pkg.dev/acme-artifacts/services/orders-api

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version-file: go.mod
      - run: go test ./...

      # JWT от GitHub меняется на токен ci-builder, ключей в репозитории нет
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.GCP_WIF_PROVIDER }}
          service_account: ${{ vars.GCP_CI_BUILDER_SA }}
      - uses: google-github-actions/setup-gcloud@v2
      - run: gcloud auth configure-docker europe-west4-docker.pkg.dev --quiet

      - uses: docker/setup-buildx-action@v3
      - id: push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: ${{ env.IMAGE }}:${{ github.sha }}
```

Что происходит с правами:

1. `permissions: id-token: write` разрешает job получить JWT от GitHub. Без этой строки `auth` падает с ошибкой получения токена.
2. `google-github-actions/auth` отправляет JWT в GCP и получает токен сервисного аккаунта `ci-builder`.
3. `configure-docker` настраивает Docker использовать этот токен для реестра.
4. `build-push-action` собирает образ и публикует его. На выходе шага — `digest` вида `sha256:4f1c...`: хеш содержимого образа.

В образ не попадает ни одного секрета приложения. Образ одинаков для staging и production, всё окружение-зависимое приходит позже. Подробнее про кеш, метки и выбор тегов — в [статье про Docker и реестр](./github-actions/04-docker-and-registry.md).

Дальше пайплайн ссылается на образ по `digest`, а не по тегу. Тег можно перезаписать, `digest` — нет. Поэтому staging и production гарантированно запускают один и тот же байт-в-байт образ.

---

## Шаг 2. CD: деплой через helm upgrade

```yaml
  deploy-prod:
    needs: [build, deploy-staging]   # deploy-staging устроен так же
    runs-on: ubuntu-latest
    environment: production          # подтверждение, vars окружения, sub в JWT
    concurrency: deploy-production   # два деплоя в прод не идут параллельно
    steps:
      - uses: actions/checkout@v4

      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.GCP_WIF_PROVIDER }}
          service_account: ${{ vars.GCP_DEPLOYER_SA }}
      - uses: google-github-actions/get-gke-credentials@v2
        with:
          cluster_name: ${{ vars.GKE_CLUSTER }}
          location: europe-west4

      - uses: azure/setup-helm@v4
      - name: Deploy
        env:
          DIGEST: ${{ needs.build.outputs.digest }}
        run: |
          helm upgrade --install orders-api ./deploy/chart \
              --namespace orders \
              -f deploy/values-prod.yaml \
              --set image.repository="$IMAGE" \
              --set image.digest="$DIGEST" \
              --wait --timeout 10m
```

Разбор по строкам:

- **`environment: production`** делает три вещи сразу: останавливает job до подтверждения ревьюером, открывает переменные окружения `production` и меняет `sub` в JWT на `repo:acme/orders-api:environment:production`. Последнее и позволяет получить токен именно деплоера production.
- **`get-gke-credentials`** пишет на runner `kubeconfig` с адресом кластера и токеном. Токен короткоживущий: после завершения job он бесполезен.
- **`helm upgrade`** отправляет в Kubernetes API отрендеренные манифесты. Значения в `--set` — адрес образа и `digest`, не секреты. Пароль от базы в команде не участвует.
- **`DIGEST` через `env`**, а не подстановкой `${{ }}` прямо в `run`. Это общее правило для GitHub Actions: подстановка выражения в скрипт превращается в текст команды, и значение из недоверенного источника может стать инъекцией.
- **`--wait`** ждёт, пока новые Pod станут готовыми. Если сервис не стартует, job упадёт по таймауту, и деплой будет виден как неуспешный. Подробнее про lint, рендер и проверку релиза — в [статье про Helm](../kubernetes/06-helm.md).

---

## Шаг 3. Что лежит в chart

Chart описывает три объекта, которые важны для конфигурации и секретов.

**`ConfigMap` — несекретная конфигурация** из `values-prod.yaml`:

```yaml
# deploy/values-prod.yaml
config:
  DB_ADDR: orders-db.prod.internal:5432
  DB_NAME: orders
  DB_USER: orders_api
  LOG_LEVEL: info
```

```yaml
# deploy/chart/templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-config
data:
  {{- toYaml .Values.config | nindent 2 }}
```

**`ExternalSecret` — заявка на секрет.** В нём нет значения, только указание: «возьми секрет `orders-api-db-password` из хранилища и положи в объект `Secret` под ключом `DB_PASSWORD`».

```yaml
# deploy/chart/templates/externalsecret.yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: orders-api-runtime
spec:
  refreshInterval: 1h          # как часто сверять значение с хранилищем
  secretStoreRef:
    kind: ClusterSecretStore
    name: gcp-secret-manager   # в каждом кластере смотрит в свой GCP-проект
  target:
    name: orders-api-runtime   # какой Secret создать
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: orders-api-db-password
```

Этот файл можно спокойно хранить в Git и показывать в логах `helm template`: он содержит имена, а не значения.

**`Deployment` — связывает образ, конфигурацию и секрет:**

```yaml
# deploy/chart/templates/deployment.yaml (фрагмент)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  annotations:
    reloader.stakater.com/auto: "true"   # перезапуск Pod при смене Secret
spec:
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      serviceAccountName: orders-api
      containers:
        - name: api
          image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
          envFrom:
            - configMapRef:
                name: orders-api-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: orders-api-runtime
                  key: DB_PASSWORD
```

Роль каждой части:

- `image: repository@digest` — неизменяемая ссылка на образ из шага 1;
- `envFrom.configMapRef` — все ключи `ConfigMap` становятся переменными окружения;
- `secretKeyRef` — переменная `DB_PASSWORD` берётся из объекта `Secret`, который создаст ESO;
- `checksum/config` — при изменении `ConfigMap` меняется шаблон Pod, и `Deployment` выкатывает новые Pod; сам по себе `ConfigMap` перезапуск не вызывает;
- аннотация Reloader — то же самое для `Secret`, но значение меняется вне Helm, поэтому перезапуск делает отдельный контроллер [Stakater Reloader](https://github.com/stakater/Reloader).

---

## Шаг 4. Runtime: как значение доходит до процесса

После `helm upgrade` в кластере параллельно происходят два процесса. Все объекты на схеме проходят через `kube-apiserver`, он опущен, чтобы был виден сам маршрут значения.

```mermaid
flowchart LR
    Helm["helm upgrade<br/>создаёт ExternalSecret"] --> ESO["ESO<br/>видит ExternalSecret"]
    SM["Secret Manager<br/>acme-orders-prod"] -->|"значение через<br/>Workload Identity"| ESO
    ESO -->|"create"| Secret["Secret<br/>orders-api-runtime"]
    Secret --> Kubelet["kubelet узла<br/>запускает контейнер"]
    Kubelet --> Proc["процесс orders-api<br/>DB_PASSWORD в env"]
```

По шагам:

1. Helm создаёт в API объекты `ExternalSecret`, `ConfigMap` и `Deployment`.
2. ESO замечает новый `ExternalSecret`. Под своим удостоверением он ходит в Secret Manager и читает последнюю версию `orders-api-db-password`.
3. ESO создаёт в namespace `orders` обычный объект `Secret` с именем `orders-api-runtime` и ключом `DB_PASSWORD`.
4. Контроллер `Deployment` создаёт новые Pod, планировщик назначает их на узлы.
5. `kubelet` узла скачивает образ по `digest`, получает из API `ConfigMap` и `Secret`, на которые ссылается Pod, и запускает контейнер с переменными окружения.
6. Процесс Go читает `DB_PASSWORD` через `os.Getenv`.

При первой установке шаги 2–3 и 4–5 идут параллельно, и Pod может начать запускаться раньше, чем ESO создал `Secret`. Тогда Pod получает статус `CreateContainerConfigError` с сообщением `secret "orders-api-runtime" not found`. Это самоизлечивающаяся ситуация: `kubelet` повторяет попытки, и после появления `Secret` контейнер запускается. Если ошибка держится дольше минуты, сломан путь секрета — см. [диагностику](#диагностика-где-порвалась-цепочка).

Подробнее про механику `kubelet`, env и тома — в [статье про доставку конфигурации и секретов](../kubernetes/10-config-and-secret-delivery.md).

---

## Шаг 5. Go-сервис читает конфигурацию

Для Go-кода вся цепочка выше не видна: он получает набор переменных окружения и не знает, откуда они пришли. Это правильное разделение: тот же бинарник работает локально с `.env`, в `docker compose` и в Kubernetes.

```go
type Config struct {
    DBAddr     string `envconfig:"DB_ADDR" required:"true"`
    DBName     string `envconfig:"DB_NAME" required:"true"`
    DBUser     string `envconfig:"DB_USER" required:"true"`
    DBPassword string `envconfig:"DB_PASSWORD" required:"true"`
    LogLevel   string `envconfig:"LOG_LEVEL" default:"info"`
}

// LogValue не даёт slog напечатать пароль, даже если Config попадёт в лог целиком.
func (c Config) LogValue() slog.Value {
    return slog.GroupValue(
        slog.String("db_addr", c.DBAddr),
        slog.String("db_user", c.DBUser),
        slog.Bool("db_password_set", c.DBPassword != ""),
    )
}

func newPool(ctx context.Context, cfg Config) (*pgxpool.Pool, error) {
    // пароль не вклеивается в строку подключения: символы вроде @ и / сломали бы URL,
    // а сама строка не должна случайно оказаться в сообщении об ошибке
    u := url.URL{
        Scheme: "postgres",
        User:   url.User(cfg.DBUser),
        Host:   cfg.DBAddr,
        Path:   "/" + cfg.DBName,
    }
    poolCfg, err := pgxpool.ParseConfig(u.String())
    if err != nil {
        return nil, fmt.Errorf("parse db config: %w", err)
    }
    poolCfg.ConnConfig.Password = cfg.DBPassword
    return pgxpool.NewWithConfig(ctx, poolCfg)
}

func main() {
    var cfg Config
    if err := envconfig.Process("", &cfg); err != nil {
        // упасть при старте, а не на первом запросе
        log.Fatalf("load config: %v", err)
    }
    slog.Info("config loaded", "config", cfg)
    // ...
}
```

Что здесь важно для всей цепочки:

- **Падение при старте.** Если `DB_PASSWORD` не пришёл, процесс завершается сразу. Pod не станет готовым, `helm upgrade --wait` упадёт, и сломанная конфигурация не дойдёт до трафика.
- **Значение не логируется.** Маскировка в CI защищает только логи пайплайна; логи приложения уходят в Loki или Elasticsearch, где их читает гораздо больше людей.
- **Секрет из файла.** Если секрет монтируется файлом, а не env, код читает путь из переменной вроде `DB_PASSWORD_FILE`. Паттерн с fallback приведён в [статье про способы доставки секретов](../../11-security/secrets-management/01-secrets-delivery-options.md).

---

## Хронология одного деплоя

Та же цепочка во времени — кто с кем и в какой момент разговаривает.

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant GCP as GCP IAM
    participant AR as Registry
    participant K8s as kube-apiserver
    participant ESO as ESO
    participant SM as Secret Manager
    participant Node as kubelet

    GH->>GCP: JWT, sub: main
    GCP-->>GH: токен builder
    GH->>AR: push образа
    AR-->>GH: digest
    Note over GH: approve production
    GH->>GCP: JWT, sub: production
    GCP-->>GH: токен deployer
    GH->>K8s: helm upgrade
    K8s->>ESO: ExternalSecret
    ESO->>SM: read secret
    SM-->>ESO: значение
    ESO->>K8s: create Secret
    K8s->>Node: запустить Pod
    Node->>AR: pull по digest
    Node->>K8s: get ConfigMap, Secret
    Note over Node: старт с DB_PASSWORD
    K8s-->>GH: Pod готовы
```

В первом JWT поле `sub` равно `repo:acme/orders-api:ref:refs/heads/main`, во втором — `repo:acme/orders-api:environment:production`: job деплоя объявляет environment, и GitHub формирует `sub` по нему.

На диаграмме видно, что значение пароля движется только между Secret Manager, ESO, kube-apiserver и `kubelet`. GitHub Actions на этом пути не появляется.

---

## Вариант GitOps: CI не ходит в кластер

В push-модели выше у CI есть доступ к production-кластеру. Это удобно, но значит, что взлом пайплайна даёт доступ к кластеру. В модели GitOps (pull-модель) доступ разворачивается в другую сторону: в кластере работает Argo CD или Flux, который сам читает желаемое состояние из Git и применяет его.

```mermaid
flowchart LR
    CI["CI<br/>сборка и push"] --> Reg["Реестр образов"]
    CI -->|"commit нового digest"| Repo["Deploy-репозиторий<br/>acme/orders-deploy"]
    Argo["Argo CD<br/>внутри кластера"] -->|"читает"| Repo
    Argo -->|"применяет манифесты"| API["kube-apiserver"]
    API --> Pod["Pod"]
```

Job деплоя вместо `helm upgrade` делает коммит в отдельный репозиторий с манифестами:

```yaml
  bump-prod:
    needs: [build]
    runs-on: ubuntu-latest
    environment: production
    steps:
      # короткоживущий токен GitHub App с правом писать только в orders-deploy
      - id: app-token
        uses: actions/create-github-app-token@v1
        with:
          app-id: ${{ vars.DEPLOY_BOT_APP_ID }}
          private-key: ${{ secrets.DEPLOY_BOT_PRIVATE_KEY }}
          repositories: orders-deploy
      - uses: actions/checkout@v4
        with:
          repository: acme/orders-deploy
          token: ${{ steps.app-token.outputs.token }}
      - env:
          DIGEST: ${{ needs.build.outputs.digest }}
        run: |
          yq -i '.image.digest = strenv(DIGEST)' envs/prod/values.yaml
          git config user.name "deploy-bot"
          git config user.email "deploy-bot@users.noreply.github.com"
          git commit -am "orders-api prod: ${DIGEST}"
          git push
```

Как меняется инвентарь секретов:

| | Push-модель | GitOps |
| --- | --- | --- |
| Доступ CI к кластеру | нужен, через OIDC | не нужен |
| Секрет пайплайна | обычно никакого, всё через OIDC | закрытый ключ GitHub App для записи в deploy-репозиторий |
| Кто ходит в Kubernetes API | runner CI | Argo CD изнутри кластера |
| Источник правды о том, что задеплоено | история запусков пайплайна | история коммитов deploy-репозитория |
| Откат | перезапуск старого пайплайна или `helm rollback` | `git revert` в deploy-репозитории |
| Секрет приложения | `ExternalSecret` в chart | тот же `ExternalSecret` в deploy-репозитории, либо SOPS или Sealed Secrets |

Путь секрета приложения в GitOps не меняется: `ExternalSecret` лежит в deploy-репозитории, Argo CD применяет его как обычный манифест, дальше работает ESO. Меняется только путь кода и то, у кого есть права на кластер.

Вместо коммита из CI можно использовать Argo CD Image Updater: он сам следит за реестром и обновляет `digest`. Тогда CI вообще не знает о деплое, но логика продвижения между окружениями переезжает в настройки Image Updater.

---

## Где может жить секрет приложения: сравнение

ESO со Secret Manager — не единственный вариант. Реальные проекты используют один из пяти подходов, и у каждого своя цена.

| Подход | Как значение попадает в Pod | Плюсы | Минусы |
| --- | --- | --- | --- |
| Секрет в CI | CI держит `DB_PASSWORD` в GitHub Secrets и создаёт `Secret` командой `kubectl create secret` или через `helm --set` | ничего не нужно устанавливать в кластер | пайплайн знает все production-пароли; ротация = перезапуск пайплайна; через `--set` значение попадает в данные релиза Helm |
| Внешнее хранилище + ESO | ESO синхронизирует значение в `Secret` | CI не видит значений; аудит и ротация в хранилище; одинаково для push и GitOps | ESO — ещё один компонент со своими правами; значение всё равно лежит в `etcd` |
| SOPS или Sealed Secrets | зашифрованный файл в Git расшифровывается внутри кластера | всё состояние в Git, удобно для GitOps | ротация требует коммита; при потере ключа кластера файлы не расшифровать |
| CSI-драйвер или Vault Agent | значение монтируется файлом прямо в Pod | объект `Secret` может не создаваться; Vault умеет выдавать временные пароли к БД | зависимость запуска Pod от драйвера или Vault; приложение читает файл, а не env |
| Идентичность нагрузки без секрета | Pod получает облачный токен по своему ServiceAccount, например для IAM-аутентификации в Cloud SQL | долгоживущего пароля нет вообще | работает только с сервисами, которые понимают облачную идентичность |

Первый вариант встречается чаще всех, потому что он самый короткий в настройке. Пример такого деплоя есть в [статье про secrets и OIDC](./github-actions/05-secrets-and-oidc.md): там job с `environment: prod` получает `DB_PASSWORD` и передаёт его скрипту деплоя. Для небольшого проекта это рабочий компромисс. Но если с ним жить долго, CI становится хранилищем всех production-паролей, и компрометация одного workflow открывает их все.

Сравнение ESO, SOPS, Sealed Secrets и Vault по моделям угроз — в [статье про Kubernetes Secrets и внешние хранилища](../../11-security/secrets-management/04-kubernetes-secrets-and-external-managers.md).

---

## Окружения: один образ, разные секреты

Staging и production запускают один и тот же `digest`. Различаются только значения, и изоляция держится на нескольких независимых границах.

| Граница | Staging | Production |
| --- | --- | --- |
| GitHub environment | `staging`, без подтверждения | `production`, required reviewers, только `main` |
| `sub` в OIDC JWT | `...:environment:staging` | `...:environment:production` |
| Сервисный аккаунт деплоера | `ci-deployer@acme-orders-staging` | `ci-deployer@acme-orders-prod` |
| Кластер | `orders-staging` | `orders-prod` |
| Values-файл | `deploy/values-staging.yaml` | `deploy/values-prod.yaml` |
| Хранилище секретов | Secret Manager в `acme-orders-staging` | Secret Manager в `acme-orders-prod` |

Имя секрета в обоих проектах одинаковое — `orders-api-db-password`. Chart при этом не содержит условий вида «если prod, то другой ключ». Разные значения получаются за счёт того, что `ClusterSecretStore` в каждом кластере смотрит в свой проект.

Такая схема защищает от ошибки конфигурации, а не только от злоумышленника. Даже если в `values-staging.yaml` по ошибке окажется production-адрес базы, пароля от неё в staging-проекте нет, и сервис просто не подключится.

---

## Ротация пароля без простоя

Ротация проверяет, действительно ли цепочка понятна: значение меняется вне пайплайна, а процесс должен его увидеть.

Проблема — окно, в котором старые Pod работают со старым паролем, а новые — с новым. В PostgreSQL у роли один пароль: если сменить его на сервере, старые Pod при следующем новом соединении получат ошибку аутентификации. Поэтому ротацию делают через две роли, которые меняются по очереди:

1. В базе есть роли `orders_api_a` (действующая) и `orders_api_b` с одинаковыми правами.
2. Для `orders_api_b` задаётся новый пароль.
3. В Secret Manager добавляется новая версия секрета с парой `orders_api_b` + новый пароль.
4. ESO подхватывает значение не позже чем через `refreshInterval` — в примере до 1 часа. Чтобы не ждать, синхронизацию можно запустить вручную: `kubectl annotate externalsecret orders-api-runtime force-sync=$(date +%s) --overwrite`.
5. `Secret` обновился, но переменные окружения работающих процессов остались прежними. Reloader замечает изменение и запускает rolling update, новые Pod стартуют уже с новым паролем.
6. После того как старых Pod не осталось, пароль `orders_api_a` отзывается. При следующей ротации роли меняются местами.

Для этой схемы `DB_USER` переносят из `ConfigMap` в тот же секрет. В Secret Manager хранится JSON вида `{"user": "orders_api_b", "password": "..."}`, а `ExternalSecret` раскладывает его по ключам `DB_USER` и `DB_PASSWORD` через `remoteRef.property`. Если имя пользователя осталось бы в `values-prod.yaml`, оно менялось бы деплоем, а пароль — синхронизацией ESO, и в промежутке новые Pod получили бы пользователя от одной пары и пароль от другой.

В MySQL 8 можно обойтись одной ролью: `ALTER USER ... RETAIN CURRENT PASSWORD` оставляет старый пароль действующим до явного `DISCARD OLD PASSWORD`.

Если приложение читает секрет из файла, а не из env, `kubelet` обновит файл без перезапуска Pod. Но тогда код должен сам перечитывать файл и пересоздавать пул соединений, иначе новый пароль будет использован только при следующем старте.

---

## Миграции базы данных и секреты

Миграции — место, где путь кода и путь секрета снова пересекаются: миграции нужен доступ к базе, обычно с более широкими правами, чем у сервиса.

Есть два принципиально разных варианта:

- **Миграции из CI.** Runner подключается к базе сам. Значит, CI нужен пароль мигратора и сетевой доступ к production-базе — ровно то, чего путь кода старается избежать.
- **Миграции внутри кластера.** Helm pre-upgrade hook или init container запускает мигратор как Pod. Пароль мигратора приходит тем же путём, что и пароль сервиса: отдельный секрет в Secret Manager → ESO → `Secret` → env. CI остаётся без доступа к базе.

Для схемы из этой статьи естественен второй вариант. Сравнение способов запуска и подробности про блокировки при параллельных репликах — в [статье про миграции в Go](../../06-databases/migrations/migrations-in-go.md).

---

## Диагностика: где порвалась цепочка

Симптом почти всегда указывает на конкретное звено. Таблица идёт в порядке цепочки.

| Симптом | Где порвалось | Что проверить |
| --- | --- | --- |
| `auth` падает, `id-token` недоступен | job не может получить JWT | `permissions: id-token: write` на уровне workflow или job |
| `Permission 'iam.serviceAccounts.getAccessToken' denied` | GCP не доверяет этому JWT | совпадает ли `sub` с привязкой: job без `environment` получает другой `sub` |
| `denied: Permission ... artifactregistry` при push | права сборщика | роль `artifactregistry.writer` у `ci-builder` на нужный репозиторий |
| `helm upgrade`: `forbidden` | Kubernetes RBAC деплоера | `RoleBinding` в namespace, имя пользователя = email сервисного аккаунта |
| Pod в `ImagePullBackOff` | права узла на реестр | роль `artifactregistry.reader` у сервисного аккаунта узла; верный ли `digest` |
| Pod в `CreateContainerConfigError`, `secret ... not found` | путь секрета | `kubectl get externalsecret -n orders`: статус должен быть `SecretSynced` |
| `ExternalSecret` в статусе `SecretSyncedError` | ESO не может прочитать хранилище | роль `secretAccessor` у SA оператора, имя секрета, проект в `ClusterSecretStore` |
| Pod стартует, в логе `password authentication failed` | значение не то или устарело | версия секрета в Secret Manager; был ли перезапуск Pod после смены `Secret` |
| После ротации часть Pod работает, часть нет | env не обновляется у живых процессов | запустил ли Reloader rolling update; отозван ли старый пароль слишком рано |

Проверять значение, не выводя его на экран:

```bash
# есть ли ключ и какой у него размер — без вывода самого значения
kubectl -n orders get secret orders-api-runtime \
    -o jsonpath='{.data.DB_PASSWORD}' | base64 -d | wc -c

# когда ESO последний раз синхронизировал секрет
kubectl -n orders get externalsecret orders-api-runtime \
    -o jsonpath='{.status.refreshTime}'
```

---

## Типичные ошибки

- **Секрет приложения в `--set` Helm.** Значение попадает в историю команд, в лог CI при ошибке рендера и в данные релиза Helm — объект `sh.helm.release.v1.orders-api.vN`, откуда его прочитает любой, у кого есть доступ на чтение `Secret` в namespace.
- **Надежда на маскировку в CI.** GitHub и GitLab заменяют на `***` только точное совпадение значения. Тот же секрет в base64, внутри JSON или разбитый на части в логе будет виден. Для производных значений нужна явная маскировка (`::add-mask::` в GitHub Actions), а лучше — не выводить их вообще.
- **Один сервисный аккаунт для всего.** Если сборщик, деплоер staging и деплоер production используют один ключ, изоляция окружений существует только в YAML пайплайна.
- **Долгоживущий JSON-ключ облака в GitHub Secrets.** Он работает годами, не ротируется и копируется между репозиториями. OIDC закрывает этот класс проблем почти бесплатно.
- **Секреты в образе.** `.env` в build context, `ARG DB_PASSWORD` в Dockerfile или файл, удалённый в следующем слое, остаются в истории слоёв образа, и любой с правом `pull` их достанет.
- **Деплой по тегу `latest` или `main`.** Staging и production могут запустить разные образы под одним тегом, а откат на «тот же тег» ничего не откатит.
- **Ожидание, что смена `Secret` сама перезапустит Pod.** Не перезапустит. Нужны Reloader, checksum-аннотация или ручной `kubectl rollout restart`.
- **`pull_request_target` с checkout кода из PR.** Такой workflow получает секреты репозитория и при этом запускает код из форка. Обычный `pull_request` из форка секретов не получает, и это защита, а не ограничение.
- **Секрет в сообщении об ошибке.** Строка подключения с паролем внутри попадает в `err.Error()`, оттуда — в лог и в трекер ошибок.

---

## Interview-ready answer

**1. Как секрет от базы данных попадает из хранилища в работающий Go-процесс?**

- Суть — пайплайн передаёт в кластер только имя секрета, а значение кластер получает сам.
- Хранилище — значение лежит в облачном Secret Manager или Vault, в отдельном проекте на каждое окружение.
- Синхронизация — External Secrets Operator по `ExternalSecret` из chart читает значение и создаёт объект `Secret` в namespace.
- Доставка — `Deployment` ссылается на `Secret` через `secretKeyRef`, `kubelet` при запуске контейнера кладёт значение в env.
- Приложение — Go читает переменную, падает при старте, если её нет, и никогда её не логирует.

**2. Чем секреты пайплайна отличаются от секретов приложения?**

- Секреты пайплайна — нужны CI на время job: доступ к реестру, облаку, кластеру; лучший вариант — короткоживущие токены через OIDC без хранимых ключей.
- Секреты приложения — нужны сервису всё время работы: пароли к БД, API-ключи; лучший вариант — значение вообще не проходит через CI.
- Следствие — при правильной схеме компрометация пайплайна не раскрывает production-пароли.

**3. Зачем OIDC в CI и как он работает?**

- Проблема — долгоживущий ключ облака в настройках репозитория живёт годами и копируется.
- Механика — job получает от GitHub подписанный JWT с репозиторием, веткой и environment, облако проверяет подпись и поле `sub` и выдаёт токен примерно на час.
- Изоляция — привязка к `sub` с `environment:production` не даёт job из PR или из staging получить токен production.

**4. Чем push-деплой отличается от GitOps с точки зрения секретов и прав?**

- Push — CI сам делает `helm upgrade`, поэтому у пайплайна есть доступ к кластеру.
- GitOps — CI только коммитит новый `digest` в deploy-репозиторий, Argo CD изнутри кластера применяет изменения; доступа к кластеру у CI нет.
- Цена GitOps — появляется секрет для записи в deploy-репозиторий и ещё один компонент в кластере.
- Секрет приложения — в обоих случаях идёт одинаково, через `ExternalSecret` или зашифрованный файл.

**5. Как один и тот же образ работает в staging и production с разными паролями?**

- Образ — собирается один раз, деплоится по `digest`, секретов внутри нет.
- Различия — values-файл окружения, отдельный кластер и отдельный GCP-проект с хранилищем секретов.
- Изоляция — `ClusterSecretStore` каждого кластера видит только свой проект, поэтому staging физически не может прочитать пароль production.

**6. Что нужно, чтобы работающий сервис увидел новый пароль после ротации?**

- Синхронизация — ESO обновит `Secret` не позже `refreshInterval` или сразу по `force-sync`.
- Env — у живого процесса не меняется, нужен новый Pod: Reloader, checksum-аннотация или `rollout restart`.
- Окно ротации — старые и новые Pod работают одновременно, поэтому старый пароль должен оставаться действующим до конца rollout: в PostgreSQL — через две чередующиеся роли, в MySQL 8 — через `RETAIN CURRENT PASSWORD`.

**7. Где в CI/CD секрет может утечь, даже если он хранится правильно?**

- Логи CI — маскируется только точное значение, base64 или JSON-обёртка видны.
- Helm — значения из `--set` сохраняются в данных релиза.
- Образ — `ARG` и файлы в build context остаются в слоях.
- Приложение — строка подключения в тексте ошибки и логирование всей структуры конфигурации.

---

## Официальные источники

- [GitHub Actions: OpenID Connect](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [GitHub Actions: Using secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [GitHub Actions: Managing environments for deployment](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [google-github-actions/auth](https://github.com/google-github-actions/auth)
- [google-github-actions/get-gke-credentials](https://github.com/google-github-actions/get-gke-credentials)
- [GKE: Role-based access control](https://cloud.google.com/kubernetes-engine/docs/how-to/role-based-access-control)
- [Secret Manager: Create and access secrets](https://cloud.google.com/secret-manager/docs/create-secret-quickstart)
- [External Secrets Operator: Google Secret Manager provider](https://external-secrets.io/latest/provider/google-secrets-manager/)
- [Kubernetes: Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Helm: helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
- [Argo CD Image Updater](https://argocd-image-updater.readthedocs.io/)
- [MySQL: Dual password support](https://dev.mysql.com/doc/refman/8.0/en/password-management.html)
