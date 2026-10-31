# Примеры конфигов

Ниже — целые, самодостаточные куски конфигурации. Узлы условные: замените имена и параметры на свои.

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
- Для `URLTestPool` дополнительно приходят `pool` и `poolSize`, для `Cascade` — `active` и `lookahead`.
- Клиент, который не знает новый тип, всё равно получает `now` и `all`, поэтому показывает группу как обычный список.
- `load-balance` не поддерживает ручной выбор: в интерфейсах её элементы не переключаются.

## 10. Проверка перед запуском

```bash
mihomo -t -f config.yaml
```

Если конфиг собран из нескольких файлов или через подписку, проверяйте итоговый файл, а не шаблон.
