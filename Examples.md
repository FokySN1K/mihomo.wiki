# Примеры конфигов

Ниже — целые, самодостаточные куски конфигурации. Узлы условные: замените имена и параметры на свои.

## Все присваиваемые параметры

Справка по полному набору полей. Каждый блок — одна группа со **всеми** ключами, которые она принимает; в комментариях указано значение по умолчанию и смысл. Блоки не обязаны загружаться вместе: `use` требует объявленного провайдера, а часть полей взаимоисключающая.

Общий провайдер для блоков с `use`:

```yaml
proxy-providers:
  airport:
    type: http
    url: "https://example.com/sub"
    interval: 3600
    path: ./providers/airport.yaml
    health-check:
      enable: false
```

### select

```yaml
proxy-groups:
  - name: full-select
    type: select

    # источники узлов: нужен хотя бы один из proxies / use / include-all*
    proxies:
      - hk-1
      - sg-1
    use:
      - airport
    include-all: false            # true = include-all-proxies + include-all-providers
    include-all-proxies: false    # все узлы из верхнеуровневой секции proxies:
    include-all-providers: false  # все proxy-provider'ы

    # фильтры (для провайдеров и для include-all-proxies)
    filter: "HK|SG`JP"            # regexp2, несколько шаблонов через `
    exclude-filter: "Expire"      # regexp2-исключение
    exclude-type: "Direct|Compatible"  # типы адаптеров через |, без учёта регистра

    # проверки
    url: https://cp.cloudflare.com/generate_204  # по умолчанию https://www.gstatic.com/generate_204
    interval: 0                   # сек; по умолчанию 0 — у select автотестов нет
    timeout: 5000                 # мс, таймаут одной проверки
    max-failed-times: 5           # ошибок подряд до внеплановой проверки
    lazy: true                    # не проверять узлы без трафика
    expected-status: "*"          # * | 204 | 200/302 | 200-400 | 200/204/401-429

    # поведение
    empty-fallback: COMPATIBLE    # прокси (не группа) на случай пустого списка
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    use-position:                 # вставить провайдера после N своих узлов
      airport: 1

    # только select
    default-selected: hk-1        # пусто или нет такого имени → первый узел
```

### url-test

```yaml
proxy-groups:
  - name: full-urltest
    type: url-test

    proxies: [hk-1, sg-1]
    use: [airport]
    include-all: false
    include-all-proxies: false
    include-all-providers: false

    filter: "HK|SG`JP"
    exclude-filter: "Expire"
    exclude-type: "Direct|Compatible"

    url: https://cp.cloudflare.com/generate_204
    interval: 300                 # сек; по умолчанию 300
    timeout: 5000                 # мс
    max-failed-times: 5
    lazy: true
    expected-status: "*"

    empty-fallback: COMPATIBLE
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    use-position:
      airport: 1

    # только url-test
    tolerance: 150                # мс, по умолчанию 150; 0 — переключаться на любой более быстрый
```

### fallback

```yaml
proxy-groups:
  - name: full-fallback
    type: fallback

    proxies: [hk-1, sg-1]         # порядок = приоритет
    use: [airport]
    include-all: false
    include-all-proxies: false
    include-all-providers: false

    filter: "HK|SG`JP"
    exclude-filter: "Expire"
    exclude-type: "Direct|Compatible"

    url: https://cp.cloudflare.com/generate_204
    interval: 300                 # сек; по умолчанию 300
    timeout: 5000                 # мс
    max-failed-times: 5
    lazy: true
    expected-status: "*"

    empty-fallback: COMPATIBLE
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    use-position:
      airport: 1

    # своих параметров у fallback нет
```

### load-balance

```yaml
proxy-groups:
  - name: full-balance
    type: load-balance

    proxies: [hk-1, sg-1]
    use: [airport]
    include-all: false
    include-all-proxies: false
    include-all-providers: false

    filter: "HK|SG`JP"
    exclude-filter: "Expire"
    exclude-type: "Direct|Compatible"

    url: https://cp.cloudflare.com/generate_204
    interval: 300                 # сек; по умолчанию 300
    timeout: 5000                 # мс
    max-failed-times: 5
    lazy: true
    expected-status: "*"

    empty-fallback: COMPATIBLE
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    use-position:
      airport: 1

    # только load-balance
    strategy: consistent-hashing  # consistent-hashing | round-robin | sticky-sessions
    hash-key: ""                  # "" | in-user; только для consistent-hashing и sticky-sessions
```

### url-test-pool

```yaml
proxy-groups:
  - name: full-pool
    type: url-test-pool

    proxies: [hk-1, sg-1]         # без вложенных групп
    use: [airport]
    include-all: false
    include-all-proxies: false
    include-all-providers: false

    filter: "HK|SG`JP"
    exclude-filter: "Expire"
    exclude-type: "Direct|Compatible"

    url: https://cp.cloudflare.com/generate_204
    interval: 300                 # сек; быстрая проверка пула, по умолчанию 300
    timeout: 5000                 # мс, таймаут одной проверки
    max-failed-times: 5
    lazy: true
    expected-status: "*"

    empty-fallback: COMPATIBLE
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    # use-position не поддерживается

    # только url-test-pool
    pool-size: 10                 # по умолчанию 10
    full-interval: 1800           # сек, по умолчанию 1800; не меньше interval
    degraded-checks: 3            # по умолчанию 3; 0 — отключить досрочную пересборку
    tolerance: 150                # мс, по умолчанию 150
    attempt-timeout: 1500         # мс, по умолчанию 1500; 0 — одна попытка на вызов
    # ordered: 1                  # номер волны холодного старта; меньше — раньше, без номера — после нумерованных
    # dial-timeout / dial-retry-limit устарели: бюджет принадлежит туннелю
```

`dial-timeout` и `dial-retry-limit` у `url-test-pool` и `cascade` **не действуют**: бюджет соединения задаёт туннель (5 секунд и до 10 повторов). Ключи принимаются ради старых профилей и сопровождаются записью в лог `ProxyGroup: <name> ignores dial-timeout/dial-retry-limit, the tunnel applies its own dial budget`.

### cascade

```yaml
proxy-groups:
  - name: full-cascade
    type: cascade

    proxies: [hk-1, sg-1]         # можно вкладывать другие группы
    use: [airport]
    include-all: false
    include-all-proxies: false
    include-all-providers: false

    filter: "HK|SG`JP"
    exclude-filter: "Expire"
    exclude-type: "Direct|Compatible"

    url: https://cp.cloudflare.com/generate_204
    interval: 300                 # сек; период проверки окна, по умолчанию 300
    timeout: 5000                 # мс
    max-failed-times: 5
    lazy: true
    expected-status: "*"

    empty-fallback: COMPATIBLE
    disable-udp: false
    hidden: false
    icon: "https://example.com/icon.png"
    # use-position не поддерживается

    # только cascade
    lookahead: 2                  # по умолчанию 2; сколько резервов держать проверенными
    max-attempts: 3               # по умолчанию lookahead + 1
    failed-cooldown: 30           # сек, по умолчанию 30; 0 — не понижать
    prefer-first: true            # по умолчанию true: возвращаться на верхний живой
    attempt-timeout: 0            # мс, по умолчанию 0 — делить бюджет вызывающего
    switch-grace: 5               # сек, по умолчанию 5; окно для пула/вложенного каскада
    # dial-timeout / dial-retry-limit устарели: бюджет принадлежит туннелю
```

## Матрица применимости

`+` — параметр поддерживается, `—` — нет, `~` — принимается ради совместимости профиля, но ни на что не влияет. В скобках — значение по умолчанию.

| Параметр | select | url-test | fallback | load-balance | url-test-pool | cascade |
|---|---|---|---|---|---|---|
| `name` | + | + | + | + | + | + |
| `type` | + | + | + | + | + | + |
| `proxies` | + | + | + | + | + (без групп) | + |
| `use` | + | + | + | + | + | + |
| `include-all` | + | + | + | + | + | + |
| `include-all-proxies` | + | + | + | + | + | + |
| `include-all-providers` | + | + | + | + | + | + |
| `filter` | + | + | + | + | + | + |
| `exclude-filter` | + | + | + | + | + | + |
| `exclude-type` | + | + | + | + | + | + |
| `url` | + | + | + | + | + | + |
| `interval` | + (0) | + (300) | + (300) | + (300) | + (300) | + (300) |
| `timeout` | + (5000) | + (5000) | + (5000) | + (5000) | + (5000) | + (5000) |
| `max-failed-times` | + (5) | + (5) | + (5) | + (5) | + (5) | + (5) |
| `lazy` | + (true) | + (true) | + (true) | + (true) | + (true) | + (true) |
| `expected-status` | + (`*`) | + (`*`) | + (`*`) | + (`*`) | + (`*`) | + (`*`) |
| `empty-fallback` | + (COMPATIBLE) | + | + | + | + | + |
| `disable-udp` | + (false) | + (false) | + (false) | + (false) | + (false) | + (false) |
| `hidden` | + (false) | + (false) | + (false) | + (false) | + (false) | + (false) |
| `icon` | + | + | + | + | + | + |
| `use-position` | + | + | + | + | — | — |
| `default-selected` | + | — | — | — | — | — |
| `tolerance` | — | + (150) | — | — | + (150) | — |
| `strategy` | — | — | — | + (consistent-hashing) | — | — |
| `hash-key` | — | — | — | + (`in-user`) | — | — |
| `pool-size` | — | — | — | — | + (10) | — |
| `full-interval` | — | — | — | — | + (1800) | — |
| `degraded-checks` | — | — | — | — | + (3) | — |
| `attempt-timeout` | — | — | — | — | + (1500) | + (0) |
| `ordered` | — | — | — | — | + | — |
| `lookahead` | — | — | — | — | — | + (2) |
| `max-attempts` | — | — | — | — | — | + (lookahead + 1) |
| `failed-cooldown` | — | — | — | — | — | + (30) |
| `prefer-first` | — | — | — | — | — | + (true) |
| `switch-grace` | — | — | — | — | — | + (5) |
| `dial-timeout`, `dial-retry-limit` | — | — | — | — | устарели | устарели |

Неизвестный для типа ключ не вызывает ошибку — декодер его молча игнорирует. Например, `tolerance` у `fallback` или `pool-size` у `url-test` просто не дадут эффекта. Поэтому сверяйтесь с матрицей, а не с тем, что конфиг загрузился.

Исключение — `dial-timeout` и `dial-retry-limit`: они больше нигде не работают, но их наличие в конфиге даёт предупреждение в лог, чтобы устаревший профиль не молчал.

## Чего в группах нет

Эти ключи на группе не работают и приводят к ошибке или сообщению в лог:

| Ключ | Поведение |
|---|---|
| `type: relay` | ошибка: `The group [X] with relay type was removed, please using dialer-proxy instead` |
| `routing-mark` | сообщение: `... was removed, please set it directly on the proxy instead` |
| `interface-name` | сообщение: `... was removed, please set it directly on the proxy instead` |
| `dialer-proxy` | сообщение: `... is not allowed, please set it directly on the proxy instead` |
| `strategy: random` | ошибка `unsupported strategy: random` |
| `hash-key: src-ip` | ошибка `unsupported hash-key: src-ip` |
| `hash-key` у `round-robin` | ошибка `... round-robin does not hash` |
| `dial-timeout`, `dial-retry-limit` | сообщение в лог: `ProxyGroup: <name> ignores dial-timeout/dial-retry-limit, the tunnel applies its own dial budget`; бюджет соединения задаёт туннель |

## 1. Без провайдеров: все типы групп

```yaml
proxies:
  - name: hk-1
    type: ss
    server: 203.0.113.10
    port: 8388
    cipher: aes-256-gcm
    password: "password"

  - name: sg-1
    type: trojan
    server: 203.0.113.11
    port: 443
    password: "password"
    sni: sg.example.com

  - name: jp-1
    type: vless
    server: 203.0.113.12
    port: 443
    uuid: 00000000-0000-0000-0000-000000000000
    tls: true
    servername: jp.example.com

  - name: us-1
    type: hysteria2
    server: 203.0.113.13
    port: 443
    password: "password"

proxy-groups:
  # ручной переключатель
  - name: Proxy
    type: select
    proxies:
      - pool
      - auto
      - balance
      - geo
      - DIRECT
    default-selected: pool

  # пул из двух лучших узлов
  - name: pool
    type: url-test-pool
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 900
    pool-size: 2
    tolerance: 40

  # самый быстрый узел (запасной вариант)
  - name: auto
    type: url-test
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    tolerance: 80

  # приоритетный failover
  - name: geo
    type: cascade
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 2
    failed-cooldown: 30

  # распределение нагрузки
  - name: balance
    type: load-balance
    strategy: consistent-hashing
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300

rules:
  - MATCH,Proxy
```

## 2. Подписка: пул + каскад + ручная группа

```yaml
proxy-providers:
  airport:
    type: http
    url: "https://example.com/api/v1/client/subscribe?token=..."
    interval: 3600
    path: ./providers/airport.yaml
    health-check:
      enable: false      # проверки делает сама группа

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - auto-pool
      - cascade
      - DIRECT

  - name: auto-pool
    type: url-test-pool
    use: [airport]
    filter: "HK|SG|JP|TW|KR"
    exclude-filter: "Expire|剩余流量|官网"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 8
    tolerance: 50
    timeout: 3000

  - name: cascade
    type: cascade
    use: [airport]
    filter: "HK|SG"
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 2
    failed-cooldown: 45

rules:
  - MATCH,Proxy
```

Почему `health-check.enable: false`: обе группы ведут собственные проверки. Если оставить проверки провайдера включёнными, он продолжит тестировать **все** узлы подписки по своему `interval`, и вся экономия пропадёт.

### Вариант: приоритет стран поверх пулов

`cascade` разрешает вложенные группы, а `url-test-pool` — нет. Поэтому «страна как пул + страна как приоритет» собирается именно так: пулы внутри каскада.

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies: [geo, auto-pool, DIRECT]

  - name: geo                 # приоритет стран
    type: cascade
    proxies:
      - hk-pool
      - sg-pool
      - jp-pool
      - auto-pool             # общий резерв по всем странам
      - DIRECT
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 1              # кандидатов мало: хватает одного проверенного резерва
    switch-grace: 10          # пул успевает переключить свой узел сам
    failed-cooldown: 45
    prefer-first: true        # вернуться на Гонконг, когда он оживёт

  - name: hk-pool
    type: url-test-pool
    use: [airport]
    filter: "香港|HK|Hong"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 3
    tolerance: 50
    degraded-checks: 2

  - name: sg-pool
    type: url-test-pool
    use: [airport]
    filter: "新加坡|SG|Singapore"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 3
    tolerance: 50
    degraded-checks: 2

  - name: jp-pool
    type: url-test-pool
    use: [airport]
    filter: "日本|JP|Japan"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 3
    tolerance: 50
    degraded-checks: 2

  - name: auto-pool           # общий резерв по всем странам
    type: url-test-pool
    use: [airport]
    filter: "HK|SG|JP|TW|KR"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 5
```

Как это работает:

- каскад проверяет активный пул и один следующий — быстрой проверкой пула, а не всех узлов подписки;
- один умерший узел внутри пула не понижает страну: пул сам переключится на другой свой узел в пределах `switch-grace`;
- страна уходит из строя, только когда у её пула не осталось живых узлов;
- полная пересборка каждого пула идёт по своему `full-interval`, независимо от каскада.

## 3. Приоритет вручную + автовыбор внутри

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - geo
      - auto
      - DIRECT

  - name: geo
    type: cascade
    proxies:
      - hk-1
      - sg-1
      - auto      # вложенная группа: если страны кончились — самый быстрый
      - DIRECT
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 1

  - name: auto
    type: url-test
    proxies: [jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    tolerance: 100
```

`cascade` разрешает вложенные группы, поэтому последним резервом может быть `auto`.

## 4. `use-position`: свои узлы + провайдер

```yaml
proxy-groups:
  - name: auto
    type: url-test
    proxies:
      - hk-own       # свои узлы идут первыми
      - sg-own
      - jp-own
    use:
      - airport
    use-position:
      airport: 1     # узлы провайдера встанут после hk-own
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    filter: "HK|SG|JP"
```

Итоговый порядок: `hk-own`, все подходящие узлы `airport`, затем `sg-own`, `jp-own`.

`use-position` работает у `select`, `url-test`, `fallback` и `load-balance`. У `url-test-pool` и `cascade` он игнорируется.

## 5. `load-balance`: три стратегии

```yaml
proxy-groups:
  # домен всегда на одном узле, пока живой
  - name: lb-domain
    type: load-balance
    strategy: consistent-hashing
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300

  # равномерное чередование соединений
  - name: lb-round
    type: load-balance
    strategy: round-robin
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300

  # клиент + адрес закрепляются за узлом на 10 минут
  - name: lb-session
    type: load-balance
    strategy: sticky-sessions
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300

  # привязка к пользователю входящего соединения
  - name: lb-user
    type: load-balance
    strategy: consistent-hashing
    hash-key: in-user
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
```

`hash-key: in-user` имеет смысл при включённой аутентификации входящих (`authentication`) и правилах `IN-USER`.

## 6. Все провайдеры сразу

```yaml
proxy-providers:
  air1:
    type: http
    url: "https://example.com/sub1"
    interval: 3600
    path: ./providers/air1.yaml
  air2:
    type: http
    url: "https://example.com/sub2"
    interval: 3600
    path: ./providers/air2.yaml

proxy-groups:
  - name: All
    type: select
    include-all: true
    exclude-type: "Compatible|Reject"
    proxies:
      - DIRECT
```

`include-all: true` добавит и все узлы из секции `proxies:`, и оба провайдера. `exclude-type` уберёт служебные адаптеры.

## 7. Полный скелет с правилами

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
external-controller: 127.0.0.1:9090
secret: "change-me"

profile:
  store-selected: true
  store-reputation: true   # помнить узлы, которые реально возили трафик

dns:
  enable: true
  listen: 0.0.0.0:1053
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16

proxy-providers:
  airport:
    type: http
    url: "https://example.com/sub"
    interval: 3600
    path: ./providers/airport.yaml
    health-check:
      enable: false

proxy-groups:
  - name: Proxy
    type: select
    proxies: [auto-pool, cascade, load, DIRECT]

  - name: auto-pool
    type: url-test-pool
    use: [airport]
    filter: "HK|TW|SG|JP"
    url: https://cp.cloudflare.com/generate_204
    interval: 120
    full-interval: 1800
    pool-size: 8

  - name: cascade
    type: cascade
    use: [airport]
    filter: "HK|SG"
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 2

  - name: load
    type: load-balance
    strategy: consistent-hashing
    use: [airport]
    url: https://cp.cloudflare.com/generate_204
    interval: 300

  - name: Streaming
    type: select
    proxies: [auto-pool, cascade, Proxy, DIRECT]

rules:
  - DOMAIN-SUFFIX,openai.com,Proxy
  - DOMAIN-SUFFIX,netflix.com,Streaming
  - DOMAIN-SUFFIX,youtube.com,Streaming
  - GEOIP,LAN,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

## 8. Готовые сценарии

| Задача | Группа |
|---|---|
| «Хочу сам выбирать страну» | [`select`](select) с узлами-странами |
| «Пусть будет самый быстрый» | [`url-test`](url-test) |
| «Пока жив HK — сидим на HK» | [`fallback`](fallback) |
| «Много узлов, не хочу грузить проверками» | [`url-test-pool`](url-test-pool) |
| «Строгий приоритет + быстрый failover» | [`cascade`](cascade) |
| «Раздать загрузки по узлам» | [`load-balance`](load-balance) |

## 9. Примечания для GUI

- JSON группы содержит `type` со значениями `Selector`, `URLTest`, `Fallback`, `LoadBalance`, `URLTestPool`, `Cascade`.
- У `URLTestPool` дополнительно приходят `pool`, `poolSize`, `fixedActive`, `nowReason`, `lastGood`, `recovering`, `suspicious` и `dataSilent`; у `Cascade` — `active`, `lookahead`, `preferFirst`, `attemptTimeout` и `switchGrace`.
- Поле `fixed` есть у `url-test`, `fallback`, пула и каскада; у `select` его нет — выбранный узел приходит в `now`.
- Клиент, который не знает новый тип, всё равно получает `now` и `all`, поэтому показывает группу как обычный список.
- `load-balance` не поддерживает ручной выбор: в интерфейсах её элементы не переключаются.
- Ядро сообщает о старте каждой проверки через хук `adapter.UrlTestStartHook(url, name)` — до того, как проба пошла. Хост (например, FlClash) получает точный список узлов, которые тестируются прямо сейчас, и подсвечивает их; `UrlTestHook(url, name, delay, cut)` приходит с результатом, в том числе для неудачной или срезанной пробы.

## 10. Проверка перед запуском

```bash
mihomo -t -f config.yaml
```

Если конфиг собран из нескольких файлов или через подписку, проверяйте итоговый файл, а не шаблон.
