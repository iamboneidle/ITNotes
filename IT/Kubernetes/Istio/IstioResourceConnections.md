___
___
# Tags
#kubernetes
___
# Содержание
- [[#1. Роли ресурсов]]
- [[#2. Связи по имени, hostname и меткам]]
- [[#3. Пример с внутренним и внешним backend]]
- [[#4. Как VirtualService выбирает HTTP-маршрут]]
___
# 1. Роли ресурсов

- `Gateway` задаёт порты, протоколы и входящие домены, которые обслуживает ingress Envoy.
- `VirtualService` (VS) задаёт правила маршрутизации и назначение запроса.
- `DestinationRule` (DR) задаёт политики подключения к выбранному сервису и его subsets. Если достаточно настроек по умолчанию и маршрут обходится без subsets, DR можно опустить.
- `ServiceEntry` (SE) добавляет описание сервиса и способ получения его endpoints в реестр Istio. SE может описывать внешние и внутренние workloads. Kubernetes Service и ClusterIP при этом не создаются.

Входной Kubernetes Service или LoadBalancer доставляет запрос до ingress Envoy. Дальше Envoy выбирает маршрут по конфигурации Istio и подключается к endpoint. Для прямого проксирования на внешнюю VM или API отдельный Egress Gateway необязателен. У ingress Envoy должен быть сетевой доступ к backend.

Чтобы определить, выходит ли трафик за пределы кластера, проследи `destination.host` до Service или ServiceEntry и проверь его endpoints. `MESH_EXTERNAL` означает, что сервис находится вне mesh. Физически его endpoints могут находиться и в Kubernetes. Kubernetes Service тоже может указывать на внешние endpoints.

[Управление трафиком в Istio](https://istio.io/latest/docs/concepts/traffic-management/) · [ServiceEntry](https://istio.io/latest/docs/reference/config/networking/service-entry/)

___
# 2. Связи по имени, hostname и меткам

| Источник | Поле | Цель | Тип связи |
|---|---|---|---|
| Gateway | `spec.selector` | labels подов Envoy | labels |
| VS | `spec.gateways` | Gateway metadata.name | имя (namespace/name при необходимости) |
| VS | `spec.hosts` | Gateway servers[].hosts | совместимость входящих доменов |
| VS | `http[].route[].destination.host` | DNS-имя Kubernetes Service или `ServiceEntry.spec.hosts` | hostname |
| VS | `destination.subset` | DR subsets[].name для того же host | имя subset |
| DR | `spec.host` | DNS-имя Kubernetes Service или `ServiceEntry.spec.hosts` | hostname |
| DR | `subsets[].labels` | labels endpoints данного сервиса | labels |
| DR | `workloadSelector.matchLabels` | клиентские workloads, для которых действует DR (в его namespace) | labels |
| SVC | `spec.selector` | labels подов приложения | labels |
| SE | `endpoints[].address` | внешний IP/адрес endpoint | адрес |
| SE | `workloadSelector.labels` | workloads, представляющие сервис | labels |

- `gateways: [golden-door]` ищет Gateway в namespace самого VirtualService. Запись `istio-system/golden-door` явно указывает другой namespace.
- `mesh` включает применение правил к sidecar-прокси внутри mesh. При отсутствии `spec.gateways` используется `mesh`. В список можно включить и `mesh`, и конкретный Gateway.
- `VirtualService.spec.hosts` задаёт входящий домен, к которому применяется правило. `destination.host` задаёт сервис, которому Envoy отправит запрос.
- Kubernetes Service выбирает поды по своему selector. Subset в DestinationRule фильтрует уже выбранные endpoints сервиса по дополнительным меткам. `DestinationRule.spec.workloadSelector` выбирает клиентские workloads в namespace правила, к прокси которых применяется политика.

[Gateway](https://istio.io/latest/docs/reference/config/networking/gateway/) · [VirtualService](https://istio.io/latest/docs/reference/config/networking/virtual-service/) · [DestinationRule](https://istio.io/latest/docs/reference/config/networking/destination-rule/)

___
# 3. Пример с внутренним и внешним backend

Все ресурсы в примере находятся в namespace `default`. Используется DNS-суффикс `cluster.local` и API `networking.istio.io/v1`. Для запуска нужны ingress Envoy с меткой `role: entrance-proxy`, входной Service с опубликованным HTTP-портом и доступные внешние endpoints. Домены и IP учебные. Манифесты в кластере не проверялись.

Сплошные стрелки показывают путь запроса, пунктирные — связи между ресурсами и workloads.

```mermaid
flowchart TD
    Client["Клиент · app.example.com:80"] --> Ingress["Входной Service / LoadBalancer"]
    Ingress --> Envoy["Ingress Envoy<br/>role: entrance-proxy"]
    Envoy -->|"остальные URI · :80"| Pods["Поды purple-monkey<br/>product: banana · edition: gold"]
    Envoy -->|"prefix /external · :8080"| Endpoints["Внешние endpoints<br/>10.20.30.40 · 10.20.30.41"]

    VS["VirtualService<br/>traffic-director"] -. "gateways: golden-door<br/>hosts: app.example.com" .-> GW["Gateway<br/>golden-door"]
    GW -. "selector: role: entrance-proxy" .-> Envoy
    VS -. "destination.host: apple-service.default.svc.cluster.local" .-> SVC["Service<br/>apple-service"]
    VS -. "destination.subset: premium-group" .-> DR["DestinationRule<br/>magic-rules"]
    DR -. "host: apple-service.default.svc.cluster.local" .-> SVC
    SVC -. "selector: product: banana" .-> Pods
    DR -. "subsets.labels: edition: gold" .-> Pods
    VS -. "destination.host: remote.example.net" .-> SE["ServiceEntry<br/>outside-catalog"]
    RemoteDR["DestinationRule<br/>remote-settings"] -. "host: remote.example.net" .-> SE
    SE -. "endpoints.address" .-> Endpoints
```

## 3.1. Ingress Envoy

Фрагмент существующего Deployment показывает, где задана метка подов. Для применения нужен полный манифест с контейнерами Envoy.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue-elephant
  namespace: default
spec:
  selector:
    matchLabels:
      role: entrance-proxy
  template:
    metadata:
      labels:
        role: entrance-proxy
    spec:
      # Здесь существующая конфигурация контейнеров Envoy
```

## 3.2. Gateway

`spec.selector` находит поды Envoy по `role: entrance-proxy`. Сервер принимает HTTP на порту 80 для `app.example.com`.

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: golden-door
  namespace: default
spec:
  selector:
    role: entrance-proxy # совпадает с labels Envoy Pod
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - app.example.com # совместимо с VS hosts
```

## 3.3. VirtualService

`gateways` связывает маршрут с `golden-door` по имени. `hosts` связывает его с доменом `app.example.com` на этом Gateway.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: traffic-director
  namespace: default
spec:
  hosts:
    - app.example.com
  gateways:
    - golden-door # Gateway metadata.name
  http:
    - match:
        - uri:
            prefix: /external
      route:
        - destination:
            host: remote.example.net # SE spec.hosts
            port:
              number: 8080
    - route:
        - destination:
            host: apple-service.default.svc.cluster.local # SVC DNS
            subset: premium-group # DR subsets.name
            port:
              number: 80
```

## 3.4. Kubernetes Service

`spec.selector` выбирает поды `product: banana`. `targetPort: 80` соответствует порту nginx.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: apple-service
  namespace: default
spec:
  selector:
    product: banana # Pod labels
  ports:
    - name: http
      port: 80
      targetPort: 80
```

## 3.5. Deployment приложения

Метка `product: banana` включает поды в Service, а `edition: gold` включает их в subset `premium-group`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: purple-monkey
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      product: banana
      edition: gold
  template:
    metadata:
      labels:
        product: banana # выбирается SVC
        edition: gold   # выбирается subset DR
    spec:
      containers:
        - name: web-server
          image: nginx:alpine
          ports:
            - containerPort: 80
```

## 3.6. DestinationRule внутреннего сервиса

Istio находит правило `magic-rules` по hostname сервиса и выбирает `premium-group` по имени subset из VirtualService. У `economy-group` в примере нет endpoints, поскольку отсутствуют поды с `edition: silver`.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: magic-rules
  namespace: default
spec:
  host: apple-service.default.svc.cluster.local
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
  subsets:
    - name: premium-group
      labels:
        edition: gold
    - name: economy-group
      labels:
        edition: silver
```

## 3.7. ServiceEntry внешнего сервиса

Маршрут использует `remote.example.net` из `spec.hosts`. При `resolution: STATIC` Envoy использует указанные адреса. Для DNS-разрешения hostname можно задать `resolution: DNS` и опустить `endpoints`.

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: outside-catalog
  namespace: default
spec:
  hosts:
    - remote.example.net
  location: MESH_EXTERNAL
  resolution: STATIC
  ports:
    - number: 8080
      name: http
      protocol: HTTP
  endpoints:
    - address: 10.20.30.40
    - address: 10.20.30.41
```

## 3.8. DestinationRule внешнего сервиса

Правило `remote-settings` сопоставляется с `ServiceEntry` по `remote.example.net`. `tls.mode: DISABLE` соответствует учебному backend с обычным HTTP.

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: remote-settings
  namespace: default
spec:
  host: remote.example.net
  trafficPolicy:
    tls:
      mode: DISABLE
    loadBalancer:
      simple: LEAST_REQUEST
    connectionPool:
      tcp:
        maxConnections: 100
```

___
# 4. Как VirtualService выбирает HTTP-маршрут

Envoy проверяет элементы `spec.http` сверху вниз и выполняет первое подходящее правило. `match` задаёт условие, `route` указывает назначение. Правило без `match` подходит для любого запроса, который дошёл до него, поэтому его ставят последним.

| URI запроса | Назначение |
|---|---|
| `/external`, `/external/users`, `/external/api/v1` | `remote.example.net:8080` |
| `/external123` | `remote.example.net:8080`, поскольку `prefix` проверяет строковый префикс |
| `/`, `/api/users`, `/health` | `apple-service:80`, subset `premium-group` |

Чтобы отправлять на внешний сервис только `/external` и пути под ним, задай два условия в одном HTTP-правиле:

```yaml
match:
  - uri:
      exact: /external
  - uri:
      prefix: /external/
```

- Элементы списка `match` объединяются через OR. Поля внутри одного элемента, например `uri` и `headers`, объединяются через AND.
- Без `rewrite` запрос `/external/users` приходит на backend с тем же путём. Если backend ожидает другой `Host` / `:authority`, его можно явно задать через `rewrite.authority`.
- При недоступности внешнего backend запрос остаётся на выбранном маршруте. Следующее HTTP-правило обслуживает запросы с другими URI.
- Несколько назначений в одном `route` с полем `weight` делят трафик, который уже попал в это HTTP-правило.

[HTTP-маршрутизация VirtualService](https://istio.io/latest/docs/reference/config/networking/virtual-service/)

___
