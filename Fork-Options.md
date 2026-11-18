# Новые опции форка: что включить и где

Здесь собраны параметры этой линии ядра, которых нет в апстриме `MetaCubeX/mihomo`, и апстрим-ключи, которые обычно включают вместе с ними (`store-selected`, `hash-key`). Для каждого — готовый блок YAML. Настройки читаются из профиля; в интерфейсах клиентов они, как правило, не выводятся, поэтому их добавляют в YAML, который получает ядро — в профиль или в шаблон подписки.

Проверить, что конфиг разбирается, можно до запуска:

```bash
mihomo -t -f config.yaml
```

## Куда что кладётся

| Раздел профиля | Ключи |
|---|---|
| верхний уровень | `probe-concurrency`, `probe-order` |
| `dns:` | `fake-ip-filter-mode: route`, `fake-ip-filter: []` |
| `profile:` | `store-selected` (апстрим, по умолчанию `true`), `store-reputation` |
| `proxies:` (узел `vless`/`trojan`) | `fragment`, `reality-opts.support-x25519mlkem768` |
| `proxy-groups:` | `type: url-test-pool`, `type: cascade`, `tolerance`, `pool-size`, `full-interval`, `degraded-checks`, `attempt-timeout`, `lookahead`, `max-attempts`, `failed-cooldown`, `prefer-first`, `switch-grace`, `use-position` |

## fake-ip только для проксируемых доменов

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-filter-mode: route
  fake-ip-filter: []          # обязательно: иначе ошибка
  fake-ip-range: 198.18.0.1/16

rules:
  - GEOSITE,private,DIRECT
  - GEOSITE,cn,DIRECT
  - MATCH,Proxy
```

- Решение принимается по живым правилам: `DIRECT` — реальный IP, прокси/`REJECT` — fake-ip, `PASS` — следующее правило, нет совпадения — реальный IP.
- На DNS срабатывают только доменные правила; `GEOIP`/`IP-CIDR`/`PROCESS-NAME` тут не участвуют.
- Полный разбор режимов, ограничений и диагностики — на странице [«Fake-IP»](Fake-IP).

## Общая очередь проб — `probe-concurrency`

```yaml
probe-concurrency: 40
```

- Верхний уровень профиля, рядом с `log-level`.
- По умолчанию `40`; значение `0` или отрицательное тоже даёт `40`.
- Больше `64` обрезается с предупреждением: `Probe concurrency 100 is above the limit, using 64`.
- Лимит общий на процесс: его делят все группы, провайдеры и ручные тесты.
- Текущее значение видно в `GET /configs` (`probe-concurrency`), изменение — в debug-логе `Probe queue: concurrency N`.

## Порядок холодных проверок — `probe-order`

```yaml
probe-order: sequential   # или parallel
```

- Верхний уровень профиля, рядом с `probe-concurrency`.
- `sequential` (по умолчанию): стартовые проверки холодных пулов идут по общей цепочке волнами. Номер волны задаёт [`ordered`](url-test-pool) у группы: меньше — раньше, одинаковые номера делят одну волну, пулы без номера идут после нумерованных в порядке объявления в `proxy-groups`.
- Волна покидает цепочку после первого живого узла; следующий dial в холодный пул повышает его проверку к голове, не дожидаясь пулов выше.
- `parallel`: цепочки нет — все холодные пулы стартуют одновременно, `ordered` ни на что не влияет.
- Значение регистронезависимо; неизвестное — ошибка разбора: `unsupported probe-order "random", want sequential or parallel`.
- Применяется на старте и через `PUT /configs`; текущее значение видно в `GET /configs` (`probe-order`).

Подробности о волнах и полосах очереди — [«Проверки здоровья»](Health-Checks).

## Память ручного выбора — `store-selected` (апстрим)

```yaml
profile:
  store-selected: true
```

- Апстрим-ключ, по умолчанию `true`; в этой линии ядра его поведение не менялось.
- Сохраняет в `cache.db` (bucket `selected`) только **ручной** выбор узла — одна запись «группа → узел» на группу.
- При старте `patchSelectGroup` читает карту и вызывает `ForceSet` у групп, реализующих `SelectAble`: `select`, `url-test`, `fallback`, `url-test-pool`, `cascade`. [`load-balance`](load-balance) в этот список не входит — у неё нет выбранного узла.
- Автоматический выбор не сохраняется: лучший узел `url-test`, текущий `fallback`, состав пула и репутация живут отдельно.
- Снимается через `DELETE /proxies/<группа>` (кроме `select`) и автоматически перед `GET /group/<группа>/delay` у SelectAble-групп, кроме `select`.
- `false` — выбор не пишется и не восстанавливается; остальное поведение групп не меняется.

Подробнее — [«Общие параметры»](Common-Options#store-selected). Сохранение оценок — следующий раздел.

## Память репутации — `store-reputation`

```yaml
profile:
  store-reputation: true
```

- По умолчанию `false`: репутация живёт только в памяти процесса.
- Включает сохранение оценок в `cache.db`; при старте они восстанавливаются (debug-лог `[Reputation] restored N nodes from cache`).
- При выключении на лету ядро сначала дописывает накопленное (`Flush`) и только потом снимает флаг; при штатном завершении `Flush` тоже выполняется.
- Репутацию использует только [`url-test-pool`](url-test-pool): холодный старт, разогрев, прореживание. На выбор `url-test`/`fallback` она не влияет.
- Нужен записываемый `cache.db`; на Android это данные приложения.
- Не путать с `store-selected`: тот хранит ручной выбор узла, этот — оценки узлов для пула.

Подробно о модели оценок — [«Репутация узлов»](Reputation).

## Пул быстрых узлов — `type: url-test-pool`

```yaml
proxy-groups:
  - name: pool
    type: url-test-pool
    proxies: [hk-1, sg-1, jp-1, us-1]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    full-interval: 1800
    pool-size: 10
    degraded-checks: 3
    tolerance: 150
    attempt-timeout: 1500
```

| Параметр | По умолчанию | Единица | Что делает |
|---|---|---|---|
| `pool-size` | `10` | узлов | целевой размер пула |
| `interval` | `300` | сек | быстрая проверка только пула |
| `full-interval` | `1800` | сек | полная проверка всех кандидатов и пересборка пула |
| `degraded-checks` | `3` | проверок | сколько быстрых проверок подряд с недобором включают внеплановую полную; `0` отключает |
| `tolerance` | `150` | мс | гистерезис быстрого узла; `0` — без него |
| `attempt-timeout` | `1500` | **мс** | предел одного члена; после него в том же соединении пробуется следующий; `0` — один dial на вызов |
| `ordered` | — | номер | место в цепочке холодного старта: меньше — раньше; равные номера делят волну; без номера — после нумерованных |

Ограничения:

- `full-interval` меньше `interval` — ошибка `full-interval 30m0s must be greater than or equal to interval 5m0s`.
- В `proxies` пула нельзя вложить группу: `url-test-pool can't contain proxy group: <name>`.
- `use-position` у пула игнорируется: его порядок — это пул, а не приоритет.
- `dial-timeout` и `dial-retry-limit` больше не действуют (см. ниже).

Полный алгоритм — [«url-test-pool»](url-test-pool).

## Каскадный failover — `type: cascade`

```yaml
proxy-groups:
  - name: cascade
    type: cascade
    proxies: [hk-1, sg-1, backup-pool]
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    lookahead: 2
    max-attempts: 3
    failed-cooldown: 30
    prefer-first: true
    attempt-timeout: 0
    switch-grace: 5
```

| Параметр | По умолчанию | Единица | Что делает |
|---|---|---|---|
| `lookahead` | `2` | кандидатов | сколько живых запасных после активного держать тёплыми |
| `max-attempts` | `lookahead + 1` | кандидатов | сколько кандидатов может перебрать одно соединение |
| `failed-cooldown` | `30` | сек | на сколько понижается неудачный кандидат |
| `prefer-first` | `true` | bool | возвращаться на верхний живой узел после восстановления; `false` — оставаться на том, кто подхватил |
| `attempt-timeout` | `0` | **мс** | предел одного кандидата; `0` — без своего предела, бюджет caller'а делится между кандидатами |
| `switch-grace` | `5` | сек | сколько вложенный пул/каскад сохраняет место после неудачного dial; `0` — понижать сразу |

Ограничения:

- `attempt-timeout` не режет кандидата, который сам умеет перебирать участников (вложенный пул или каскад): у него свой бюджет.
- `use-position` у каскада игнорируется: порядок `proxies` — это приоритет.
- `dial-timeout` и `dial-retry-limit` больше не действуют (см. ниже).

Полный алгоритм — [«cascade»](cascade).

## Плоскость данных — `dataSilent`

Отдельной опции нет — это поведение ядра: группа следит за первым ответом узла и не считает успешный dial доказательством, что узел везёт поток.

- Пул и каскад ставят узел с тишиной после рукопожатия в отметку: пул — от `30` с до `5` мин, каскад — от `3` до `5` мин;
- `url-test`, `fallback` и `load-balance` считают оборванный поток неудачным dial'ом — срабатывает `max-failed-times`;
- проверка на тестовый URL такую отметку не снимает: доказательством служит только пришедший ответ;
- у пула, со второго страйка — `DataFailed` в [репутацию](Reputation); каскад репутацию не ведёт.

Включать ничего не нужно. Видно в `GET /proxies/<pool>` полем `dataSilent`. Подробно — [«Data-plane failover»](Data-Plane-Failover).

## Гистерезис `url-test` — `tolerance`

```yaml
proxy-groups:
  - name: auto
    type: url-test
    proxies: [hk-1, sg-1, jp-1]
    url: https://cp.cloudflare.com/generate_204
    tolerance: 150
```

- По умолчанию `150` мс: текущий узел сохраняется, пока он не станет медленнее лучшего **строго больше** чем на `tolerance`.
- `0` — переключаться на любой более быстрый узел.
- У [`url-test-pool`](url-test-pool) тот же параметр и тот же дефолт.

## Фрагментация TLS — `fragment` у `vless` и `trojan`

```yaml
proxies:
  - name: node
    type: vless
    server: example.com
    port: 443
    uuid: 00000000-0000-0000-0000-000000000000
    tls: true
    servername: example.com
    fragment:
      enabled: true
      packets: tlshello
      length: 10-20      # байты
      delay: 0           # мс
```

- Работает только у `vless` и `trojan`, на уровне сырого соединения — до транспорта, поэтому покрывает `tcp`, `ws`, `http`, `h2`, `xhttp` у vless и `tcp`, `ws`, `grpc` у trojan.
- Первый TLS-рекорд (ClientHello) переписывается в серию маленьких рекордов; TLS разрешает handshake-сообщению занимать несколько рекордов, поэтому соединение не ломается.
- `length` — диапазон размеров куска в байтах, по умолчанию `10-20`.
- `delay` — диапазон пауз между кусками в миллисекундах, по умолчанию `0` (вся серия уходит одним write; так надёжнее против DPI, который роняет hello, размазанный по сегментам).
- `packets` — реализован только `tlshello`; любое другое значение молча отключает фрагментацию, как и некорректный `length`/`delay` — плохая опция не должна ломать dialing.
- Если подписка несёт xray-параметр `fm` (`FinalMask` с `tcp.fragment`), конвертер сам создаёт `fragment` с `enabled: true`, `packets: tlshello` и переносит `length`/`delay`.

## REALITY: пост-квантовый key share — `support-x25519mlkem768`

```yaml
proxies:
  - name: node
    type: vless
    server: example.com
    port: 443
    uuid: 00000000-0000-0000-0000-000000000000
    tls: true
    servername: example.com
    reality-opts:
      public-key: <base64>
      short-id: <hex>
      support-x25519mlkem768: true
```

- Лежит внутри `reality-opts`.
- По умолчанию `true`: key share `X25519MLKEM768` остаётся в ClientHello. Так делают xray-клиенты и браузеры, под которые маскируется трафик; hello без него заметно меньше и выглядит иначе.
- `false` убирает пост-квантовый key share — на случай сервера или промежуточного звена, которое его не принимает.

## `hash-key: in-user` у `load-balance`

Ключ уже есть в этой линии ядра (пришёл из апстрима) и описан отдельно:

```yaml
proxy-groups:
  - name: per-user
    type: load-balance
    strategy: consistent-hashing
    hash-key: in-user
    proxies: [hk-1, sg-1, jp-1]
```

- Работает с хеширующими стратегиями: `consistent-hashing` (по умолчанию) и `sticky-sessions`; с `round-robin` — ошибка `round-robin does not hash`.
- У группы всегда одна стратегия: `strategy` — скаляр, комбинировать значения нельзя.

Подробности — [«load-balance»](load-balance).

## Устаревшие ключи: `dial-timeout` и `dial-retry-limit`

У `url-test-pool` и `cascade` эти ключи ещё принимаются, но ничего не делают: бюджет соединения задаёт туннель. В лог пишется предупреждение:

```
ProxyGroup: <name> ignores dial-timeout/dial-retry-limit, the tunnel applies its own dial budget
```

Вместо них используйте `attempt-timeout`. У остальных типов групп эти ключи просто игнорируются, причём без предупреждения.

## Как проверить, что включилось

1. Разбор конфига: `mihomo -t -f config.yaml` — ошибки вроде `full-interval ... must be greater than or equal to interval` видны сразу.
2. `GET /configs` — содержит `probe-concurrency` и `probe-order`.
3. `GET /proxies/<name>`:
   - у пула — `pool`, `poolSize`, `fixedActive`, `nowReason`, `lastGood`, `recovering`, `suspicious`, `dataSilent`;
   - у каскада — `active`, `lookahead`, `preferFirst`;
   - у `url-test`/`fallback`/пула/каскада — `fixed`: сохранённый ручной выбор; после перезапуска с `store-selected: true` он должен остаться тем же.
4. Логи:
   - `Probe queue: concurrency N` — debug, при смене лимита;
   - `[Reputation] restored N nodes from cache` — debug, при восстановлении репутации;
   - `ProxyGroup: <name> start smart warm-up of N candidates` — info, разогрев пула;
   - `ProxyGroup: <name> measured nothing alive, the next full health check is postponed by ...` — info, простой пула;
   - `Probe concurrency N is above the limit, using 64` — warn;
   - предупреждение про `dial-timeout`/`dial-retry-limit` — warn.
5. fake-ip: `nslookup` через DNS ядра — direct-домен должен вернуть настоящий адрес, проксируемый — адрес из `fake-ip-range`.

## Частые ошибки включения

- **`route` + непустой `fake-ip-filter`** — ошибка `dns.fake-ip-filter is ignored in 'route' mode, remove it or use 'rule' mode`. По умолчанию в конфиге уже три домена, поэтому нужен явный `fake-ip-filter: []`.
- **`full-interval` меньше `interval`** — ошибка загрузки.
- **Перепутаны единицы** — `attempt-timeout` в миллисекундах, а `interval`, `full-interval`, `failed-cooldown`, `switch-grace` в секундах.
- **`pool-size`** — это цель, а не жёсткий лимит: пока живы меньше узлов, пул работает с тем, что есть.
- **`probe-concurrency` больше 64** — молча (с предупреждением) обрезается до 64.
- **`ordered: -1`** — ошибка разбора `ordered -1 must be a non-negative integer`: это позиция в цепочке, а не приоритет с минусом.
- **Неизвестный `probe-order`** — ошибка `unsupported probe-order "random", want sequential or parallel`; допустимы только `sequential` и `parallel`.
- **Ожидание порядка при `probe-order: parallel`** — цепочки нет, все холодные пулы проверяются одновременно, `ordered` не действует.
- **`fragment` с `packets`, отличным от `tlshello`** — фрагментация не включится, ошибки не будет.
- **`store-reputation: true` без записи в `cache.db`** — оценки не переживут перезапуск.
- **`store-selected: false`** — ручной выбор узла не сохраняется: после перезапуска `select` вернётся к `default-selected`, а автоматические группы — к своему выбору.
- **Ожидание, что `store-selected` сохранит выбор в `load-balance`** — у неё нет выбранного узла, сохранять нечего.
- **Ожидание, что `attempt-timeout` ограничит вложенный пул** — нет, у вложенной группы свой бюджет; для неё работает `switch-grace`.
