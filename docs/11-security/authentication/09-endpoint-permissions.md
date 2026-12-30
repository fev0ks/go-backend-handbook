# Права для эндпоинтов

## Содержание

- [Кто за что отвечает](#кто-за-что-отвечает)
- [Где хранить роли](#где-хранить-роли)
- [Где указать право для метода](#где-указать-право-для-метода)
- [Пример для gRPC](#пример-для-grpc)
- [Пример для REST](#пример-для-rest)
- [Что делать при появлении нового метода](#что-делать-при-появлении-нового-метода)
- [Аудит](#аудит)
- [Interview-ready answer](#interview-ready-answer)

Анна работает финансовым менеджером и оформляет возврат платежа. Сервису нужно понять, какое право требуется для этого метода и есть ли оно у Анны. Если вести список методов вручную в отдельной системе, он со временем разойдётся с кодом. Здесь разобрано, как этого избежать.

---

## Кто за что отвечает

| Участник | Что делает | В примере |
| --- | --- | --- |
| Keycloak | Проверяет вход и выдаёт токен | Подтверждает, что это Анна |
| PEP (Policy Enforcement Point), обработчик перед методом API | Спрашивает решение и применяет его | Пропускает запрос или возвращает отказ |
| PDP (Policy Decision Point), сервис прав | Решает, можно ли выполнить действие | Находит у роли Анны право на возврат |

```text
Вход:    Анна → Keycloak → токен

Запрос:  Анна + токен → PEP: для Refund нужно payments.refund
                         PEP → PDP: есть ли у Анны payments.refund?
                         PEP ← PDP: да
                         PEP → метод Refund
```

PDP может быть и функцией внутри сервиса. Отдельный сервис нужен, когда одни и те же роли используют несколько приложений. Сами модели доступа описаны в главе [Авторизация и RBAC](./07-authorization-and-rbac.md).

---

## Где хранить роли

В этом решении токен сообщает только идентификатор пользователя (`sub`). Роли и права хранит PDP:

```sql
CREATE TABLE permissions (
    name        text PRIMARY KEY,
    description text NOT NULL
);

CREATE TABLE role_permissions (
    role       text NOT NULL,
    permission text NOT NULL REFERENCES permissions (name),
    PRIMARY KEY (role, permission)
);

CREATE TABLE user_roles (
    user_id uuid NOT NULL,
    role    text NOT NULL,
    PRIMARY KEY (user_id, role)
);
```

Имя, почта и пароль остаются в системе входа. Внешний ключ не даст выдать роли право с опечаткой в названии.

Для проверки хватает одного запроса:

```sql
SELECT EXISTS (
    SELECT 1
    FROM user_roles ur
    JOIN role_permissions rp ON rp.role = ur.role
    WHERE ur.user_id = $1 AND rp.permission = $2
);
```

| Где роль пользователя | Плюс | Минус |
| --- | --- | --- |
| В PDP | После отзыва роли следующий запрос получит отказ, если PDP не кеширует права | PDP участвует в каждом запросе |
| В токене | Роль известна без обращения к базе | Старая роль действует, пока не истечёт токен |

Роли в токене бывают нужны готовым корпоративным системам. Тогда роль описывают в одном месте, например в сервисе доступов или в Git, а в Keycloak и PDP её переносит автоматика. Если роль уже есть в Keycloak, но ещё не дошла до PDP, он отвечает отказом.

---

## Где указать право для метода

| Вариант | Что получает PDP | Плюс | Минус |
| --- | --- | --- | --- |
| Право — это имя метода | `/payments.v1.Payments/Refund` | Самая простая схема | Каждый новый метод нужно выдавать ролям |
| Связь метода и права хранится в PDP | Имя метода | Право метода меняется без деплоя | Метод переименовали, а запись в PDP забыли |
| Право указано в коде рядом с методом | `payments.refund` | Связь проходит ревью вместе с методом | Чтобы сменить право, нужен деплой |

Третий вариант подходит большинству сервисов. Список методов не нужно вести отдельно, а несколько методов могут использовать одно право. Второй вариант оправдан, когда связи действительно приходится менять без деплоя.

---

## Пример для gRPC

Право записывают в собственную настройку метода (`option`). Сначала её объявляют:

```proto
extend google.protobuf.MethodOptions {
    string permission = 50001;
}
```

Затем указывают у метода:

```proto
service Payments {
    rpc Refund(RefundRequest) returns (RefundResponse) {
        option (auth.v1.permission) = "payments.refund";
    }
}
```

При запуске сервис собирает права всех методов из сгенерированного кода. Если право забыли, он не запустится:

```go
func loadPermissions(file protoreflect.FileDescriptor) (map[string]string, error) {
    permissions := make(map[string]string)
    for i := range file.Services().Len() {
        service := file.Services().Get(i)
        for j := range service.Methods().Len() {
            method := service.Methods().Get(j)
            name := fmt.Sprintf("/%s/%s", service.FullName(), method.Name())
            permission := proto.GetExtension(method.Options(), authv1.E_Permission).(string)
            if permission == "" {
                return nil, fmt.Errorf("у метода %s не указано право", name)
            }
            permissions[name] = permission
        }
    }
    return permissions, nil
}
```

Перехватчик (`interceptor`) находит право вызванного метода и спрашивает PDP:

```go
func authorize(pdp PDP, permissions map[string]string) grpc.UnaryServerInterceptor {
    return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, next grpc.UnaryHandler) (any, error) {
        permission, ok := permissions[info.FullMethod]
        if !ok {
            return nil, status.Error(codes.PermissionDenied, "forbidden")
        }

        allowed, err := pdp.Allowed(ctx, Check{
            UserID:     userIDFromContext(ctx),
            Permission: permission,
            Operation:  info.FullMethod, // только для журнала
            RequestID:  requestIDFromContext(ctx),
        })
        if err != nil {
            return nil, status.Error(codes.Unavailable, "authorization unavailable")
        }
        if !allowed {
            return nil, status.Error(codes.PermissionDenied, "forbidden")
        }
        return next(ctx, req)
    }
}
```

`userIDFromContext` возвращает `sub` из токена, который уже проверил предыдущий перехватчик. У примера два ограничения:

- **Методы без входа.** Стандартная проверка здоровья gRPC описана в чужом proto-файле, поэтому получит отказ. Такие методы перечисляют в отдельном коротком списке исключений.
- **Потоковые методы.** Для них нужен такой же `StreamServerInterceptor`.

---

## Пример для REST

В REST право указывают при регистрации маршрута:

```go
routes := []Route{
    {"GET /payments", "payments.read", listPayments},
    {"GET /payments/{id}", "payments.read", getPayment},
    {"POST /payments/{id}/refund", "payments.refund", refundPayment},
}
```

Функция регистрации требует право у каждого маршрута и добавляет проверку перед обработчиком:

```go
func register(mux *http.ServeMux, pdp PDP, routes []Route) error {
    for _, route := range routes {
        if route.Permission == "" {
            return fmt.Errorf("у маршрута %s не указано право", route.Pattern)
        }
        mux.Handle(route.Pattern, require(pdp, route.Permission, route.Handler))
    }
    return nil
}

func require(pdp PDP, permission string, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        allowed, err := pdp.Allowed(r.Context(), Check{
            UserID:     userIDFromContext(r.Context()),
            Permission: permission,
            Operation:  r.Pattern, // только для журнала
            RequestID:  requestIDFromContext(r.Context()),
        })
        if err != nil {
            http.Error(w, "authorization unavailable", http.StatusServiceUnavailable)
            return
        }
        if !allowed {
            http.Error(w, "forbidden", http.StatusForbidden)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

`r.Pattern` появился в Go 1.23 и содержит шаблон маршрута: `POST /payments/{id}/refund`, а не `/payments/42/refund`. По шаблону в журнале легко найти все возвраты.

Если права проверяет общий шлюз, код сервиса ему недоступен. Право тогда описывают в OpenAPI:

```yaml
/payments/{id}/refund:
    post:
        x-permission: payments.refund
```

`x-permission` — собственное поле. Шлюз должен сам загрузить спецификацию и найти в ней право для запроса.

---

## Что делать при появлении нового метода

| Что добавили | Что менять в PDP |
| --- | --- |
| Метод с существующим правом | Ничего. Он доступен всем ролям с этим правом |
| Метод с новым правом | При деплое сервис отправляет в PDP название права. Какие роли его получат, решает человек |
| Метод без права | Сервис не запустится |

Перед тем как использовать существующее право, стоит проверить, кому оно выдано. Если смотреть платежи могут все менеджеры, а выгружать только некоторые, для `GET /payments/export` нужно отдельное право `payments.export`.

Право отвечает на вопрос «можно ли Анне делать возвраты вообще». Условие «только в своём регионе» проверяет сервис платежей после загрузки записи, потому что регион конкретного платежа известен ему.

---

## Аудит

Если PDP получает только право, в журнале не видно, какой метод вызвали. Запись `payments.read` может означать и список, и карточку платежа. Поэтому вместе с правом передают имя метода. На решение оно не влияет.

```json
{
    "user_id": "01980000-0000-7000-8000-000000000001",
    "permission": "payments.refund",
    "operation": "/payments.v1.Payments/Refund",
    "request_id": "req-123",
    "allowed": true
}
```

На разные вопросы отвечают разные источники:

| Вопрос | Где искать ответ |
| --- | --- |
| Кто пытался вызвать метод и что решил PDP? | Журнал PDP |
| Чем закончилась операция? | Журнал сервиса платежей: «возврат платежа 42 на 5 000 ₽» |
| Какие методы были доступны Анне в марте? | История ролей и прав в PDP и версия кода, которая тогда работала |

Журналы PDP и сервиса связывают по `request_id`. Таблицы выше хранят только текущее состояние, поэтому для третьего вопроса нужна отдельная история изменений. Если такие отчёты строят часто, при деплое сервис может отправлять в PDP список методов и их прав как справочник.

---

## Interview-ready answer

**1. Как связать эндпоинт с правом?**

- Код — право указывают рядом с методом: в proto option для gRPC или при регистрации маршрута для REST.
- Проверка — обработчик перед методом передаёт в PDP пользователя и право, а затем применяет ответ.

**2. Нужно ли добавлять в PDP каждый новый эндпоинт?**

- Существующее право — в PDP ничего менять не нужно.
- Новое право — название добавляется при деплое, а роли для него выбирает человек.

**3. Почему роль не хранится в токене?**

- Отзыв — старая роль действовала бы до истечения токена.
- Цена — PDP участвует в каждом запросе, и при его сбое защищённые методы недоступны.

**4. Что записывать для аудита?**

- PDP — пользователя, право, имя метода и решение.
- Сервис — фактический результат операции.
- Связь — обе записи содержат один `request_id`.
