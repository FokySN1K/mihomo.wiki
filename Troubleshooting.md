# Типичные ошибки

Ошибки разбора видны сразу: `mihomo -t -f config.yaml` печатает сообщение и завершается с ненулевым кодом. Ошибки поведения видны только в работе — для них есть отдельный раздел с диагностикой.

## Ошибки разбора конфига

### `use or proxies missing`

В группе нет ни `proxies`, ни `use`, ни `include-all*`. Добавьте источник узлов.

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - DIRECT
```

### `'<name>' not found`

Имя в `proxies` не найдено среди прокси и групп. Частые причины:

- опечатка в имени узла;
- узел объявлен после группы, но имена регистрозависимы;
- узел находится в провайдере, а не в секции `proxies:` — тогда его нужно подключать через `use`, а не по имени.

### ``proxy group <name> can't contains in `use` ``

В `use` указана группа, а не провайдер. `use` принимает только имена из `proxy-providers`.

### `url-test-pool can't contain proxy group: <name>`

В `proxies` пула лежит другая группа. Уберите вложенность или используйте `cascade`.

### `full-interval <a> must be greater than or equal to interval <b>`

У `url-test-pool` полная проверка назначена чаще быстрой. Сделайте `full-interval` больше или равным `interval`.

### `unsupported type: <type>`

Неизвестный `type`. В этом форке поддерживаются `select`, `url-test`, `fallback`, `load-balance`, `url-test-pool`, `cascade`. Отдельно:

- `type: relay` → `The group [X] with relay type was removed, please using dialer-proxy instead`;
- конфиг с новыми типами не загрузится в апстриме `MetaCubeX/mihomo` — нужен бинарник этого форка.

### `empty fallback proxy '<name>' not found`

`empty-fallback` указывает на несуществующее имя **или на группу**. Указать группу нельзя даже при её наличии. Проверьте имя: `DIRECT`, `REJECT`, `COMPATIBLE` или конкретный узел.

### `the duplicate name`

Имя группы совпало с именем прокси или провайдера. Переименуйте группу.

### `The group [...] with routing-mark configuration was removed`

`routing-mark`, `interface-name` и `dialer-proxy` больше не задаются на группе. Переносите их на конкретный прокси.

### `unsupported strategy` / `unsupported hash-key`

- стратегии: `consistent-hashing` (или пусто), `round-robin`, `sticky-sessions`;
- `hash-key`: только `in-user`;
- `hash-key` с `round-robin` запрещён.

### `dial-timeout` / `dial-retry-limit` больше не работают

Оба ключа на группе устарели: бюджет соединения принадлежит туннелю (`5` с, до `10` попыток), а группа лишь переключает кандидатов внутри этого бюджета. При загрузке в лог пишется предупреждение:

```
ProxyGroup: <name> ignores dial-timeout/dial-retry-limit, the tunnel applies its own dial budget
```

Уберите ключи из профиля — на поведение они больше не влияют. Ограничить одну попытку внутри группы умеют только [`url-test-pool`](url-test-pool) и [`cascade`](cascade) параметром `attempt-timeout`.

### `dns.fake-ip-filter is ignored in 'route' mode, remove it or use 'rule' mode`

Режим `fake-ip-filter-mode: route` не принимает собственный список `fake-ip-filter`: решение принимается по живым `rules:`. При этом в конфиге по умолчанию уже лежат три домена (`dns.msftnsci.com`, `www.msftnsci.com`, `www.msftconnecttest.com`), поэтому одного `fake-ip-filter-mode: route` недостаточно — список нужно явно очистить:

```yaml
dns:
  enhanced-mode: fake-ip
  fake-ip-filter-mode: route
  fake-ip-filter: []
```

Неизвестное значение режима (`routing`, `rules` и т.п.) даёт `invalid mode`, а режим без `enhanced-mode: fake-ip` ни на что не влияет. Разбор режима — на странице [«Fake-IP»](Fake-IP).

## Группа ведёт себя не так, как ожидается

### Фильтр `filter` не применяется

`filter` работает для **провайдеров**, а не для узлов, перечисленных в `proxies` руками. Если группа собрана из `proxies`, фильтр молча ничего не отфильтрует.

- Для провайдера: `use: [airport]` + `filter: "HK|SG"` — работает.
- Для своих узлов: `include-all-proxies: true` + `filter` — работает (фильтр применяется при разборе).
- Иначе — перечисляйте нужные узлы в `proxies` вручную.

### Группа пустая, в интерфейсе один `COMPATIBLE`

Группа не нашла ни одного узла и ушла в `empty-fallback`. Проверьте:

1. Провайдер действительно загрузился (файл в `path` не пуст, загрузка не упала по сети).
2. `filter` не слишком строгий — попробуйте убрать его.
3. Имена в `proxies` существуют.

`COMPATIBLE` означает «выпускать трафик напрямую, без прокси».

### `url-test` всегда выбирает первый узел

Скорее всего, проверки ещё не прошли:

- `lazy: true` и через группу не было трафика;
- `expected-status` не совпадает с кодом ответа тестового URL, и все узлы считаются мёртвыми;
- `interval` слишком большой, а ядро только запустилось.

Проверьте вручную:

```bash
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/proxies/auto/delay?url=https://cp.cloudflare.com/generate_204&timeout=5000&expected=204"
```

### `url-test` постоянно переключается между узлами

Поднимите `tolerance`. Значение 100–200 мс обычно убирает дребезг между узлами с близкой задержкой.

### `fallback` не возвращается на верхний узел

Возврат происходит при следующей успешной проверке верхнего узла — то есть после тика `interval` (и только если был трафик при `lazy: true`). Принудительно можно так:

```bash
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/proxies/geo/delay?url=https://cp.cloudflare.com/generate_204&timeout=5000&expected=204"
```

### `cascade` не возвращается на верхний узел

По умолчанию `prefer-first: true`, и возврат происходит сам: при следующей проверке окна группа делает активным первый живой кандидат в порядке `proxies`. Возврата не будет, если:

- верхний узел всё ещё не проходит проверку — он честно мёртв;
- стоит `prefer-first: false` — группа держится за активный узел, пока тот жив;
- проверка ещё не наступила: не прошёл `interval`, а при `lazy: true` через группу не было трафика;
- узел закреплён вручную — `Set` держит его первым, пока он жив.

Принудительно запустить проверку группы (именно её собственный чек, а не разовую проверку отдельного узла):

```bash
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/proxies/cascade/delay?url=https://cp.cloudflare.com/generate_204&timeout=5000&expected=204"
```

Снять ручную фиксацию, чтобы проверка сама расставила приоритеты (для `select` этот запрос вернёт `400`):

```bash
curl -X DELETE -H "Authorization: Bearer <secret>" \
  http://127.0.0.1:9090/proxies/cascade
```

### `cascade` рвёт соединение на `attempt-timeout`

Если задан `attempt-timeout`, каждая попытка через кандидата ограничена им. Узел, не открывший соединение за это время, считается медленным и заменяется следующим; первый срез понижает его на `3` секунды и запускает фоновую перепроверку, а три среза за минуту — эскалация до полного `failed-cooldown`:

```
ProxyGroup: <name> candidate hk-1 was cut by attempt-timeout 3 times, demoted for 30s
```

Частые срезы означают, что `attempt-timeout` слишком мал (нормальный TLS-хендшейк бывает дольше `3` с) или узел перегружен. Поставьте `attempt-timeout: 0` — тогда группа не режет попытку сама, а делит бюджет вызывающего.

### `url-test-pool` каждые несколько минут делает полную проверку

Пул считается «неполным»: в последних быстрых проверках он терял членов, и после `degraded-checks` таких проверок (по умолчанию 3) запускается полная. Причины:

- живых узлов меньше `pool-size` — уменьшите размер пула;
- узлы нестабильны и часть пула постоянно отваливается;
- `degraded-checks` слишком мал.

Поставьте `degraded-checks: 0`, если досрочная пересборка не нужна.

### `url-test-pool` перестал проверять узлы

Полная проверка, не нашедшая ни одного живого узла, включает **outage backoff**: следующая полная проверка откладывается на `full-interval` с удвоением за каждую пустую волну (максимум `6` часов, плюс джиттер), а вместо неё проверяются три canary-члена. В логе:

```
ProxyGroup: <name> measured nothing alive, the next full health check is postponed by 30m0s
```

Это защита от шторма проверок при отказе сети, а не признак, что пул сломался. Backoff снимается сам: canary или быстрая проверка нашли живого, прошёл успешный диалап, обновился провайдер или сменилась сеть.

```
ProxyGroup: <name> left the outage backoff (empty full checks: 2): a quick check measured a member
```

### Узлы проходят проверку, а соединения висят

Проба отвечает на `HEAD` за миллисекунды, а пользовательский поток после рукопожатия не получает ни байта. Такой узел уже наказан: пул и каскад ставят ему отметку и уходят на другого члена, а в лог пишут:

```
ProxyGroup: <name>: hk-1 accepted the handshake and went silent (handshake accepted without an answer), keep it out for 30s
```

Проверьте `dataSilent` у пула в `GET /proxies/<name>`: если узел появляется там снова и снова, он принимает рукопожатие и не везёт трафик — уберите его из подписки или опустите в приоритете. Отметку не снимает успешная проба: доказательством служит только пришедший ответ. Подробно — [«Data-plane failover»](Data-Plane-Failover).

### Пул на старте проверяет не все узлы

С `lazy: true` пул делает «умный разогрев»: он проверяет `pool-size` узлов с лучшей репутацией, а не весь список.

```
ProxyGroup: <name> start smart warm-up of 10 candidates
```

Для нового профиля без истории это первые `pool-size` узлов из списка; для профиля с сохранённой репутацией — те, что раньше возили трафик. Полную картину даёт только полная проверка, она пройдёт по расписанию.

### Репутация не сохраняется

По умолчанию оценки живут только в памяти и обнуляются при перезапуске. Включите:

```yaml
profile:
  store-reputation: true
```

Запись идёт в `cache.db` батчами раз в `15` с и при применении конфига. После старта в debug-логе появляется `[Reputation] restored N nodes from cache`; если строки нет — сохранения не было, ключ выключен или уровень лога выше `debug`. В API оценок нет: они нужны только пулу.

### Проверки всё равно идут по всем узлам

Провайдер, подключённый к `url-test-pool` или `cascade`, продолжает тестировать всё, если у него включён собственный `health-check`. Отключите:

```yaml
proxy-providers:
  airport:
    # ...
    health-check:
      enable: false
```

Группа не может отключить чужой тикер провайдера: она лишь не регистрирует в нём свой URL.

### Проверки идут дольше обычного или дублируются

Все проверки групп идут через одну очередь, поэтому у них общий `probe-concurrency` (`40` по умолчанию, максимум `64`). Если в логе:

```
Probe concurrency 100 is above the limit, using 64
```

— в конфиге слишком большое значение, ядро обрежет его до `64`.

```
Probe queue: auto queued 10 probes (3 already in flight)
```

— три из десяти проб уже выполнялись для другой группы: повторно они не запускаются, результат переиспользуется (ключ совпадает по узлу, URL, `expected-status` и `timeout`). Сильно занижать `probe-concurrency` тоже не стоит: проверки групп встанут в очередь и выбор узла начнёт запаздывать.

### Холодные пулы проверяются не сразу

Это штатное поведение `probe-order: sequential`: стартовые проверки холодных пулов идут волнами по цепочке, а не все одновременно. Место в цепочке задаёт `ordered` у пула:

- первый dial в пул повышает его проверку к голове — трафик не ждёт пулы, объявленные выше;
- пул без `ordered` не «забыт»: такие пулы идут после нумерованных в порядке объявления в `proxy-groups`;
- чтобы все пулы проверялись сразу, поставьте `probe-order: parallel` — тогда `ordered` не действует.

Если порядок не тот, что ожидали, проверьте `GET /configs`: ключ `probe-order` показывает действующий режим. Подробно о волнах — [«Проверки здоровья»](Health-Checks) и [«url-test-pool»](url-test-pool).

### Ручной выбор не работает

- `load-balance` не поддерживает выбор — `PUT` вернёт `400 Must be a Selector`.
- Для `select`, `url-test`, `fallback`, `url-test-pool`, `cascade` выбор работает.
- `DELETE` (снять фиксацию) работает у всех, кроме `select` и `load-balance`: у `select` роль фиксации играет сам выбранный узел.
- После перезапуска выбор восстанавливается только при `store-selected: true` (по умолчанию).

### Выбор сбрасывается после перезапуска

```yaml
profile:
  store-selected: true
```

Значение по умолчанию — `true`; если в конфиге явно стоит `false`, выбор не сохраняется. Также проверьте, что каталог с `cache.db` доступен на запись.

### `expected-status: 204`, а узлы «мертвы»

Тестовый адрес отвечает другим кодом. Для `https://cp.cloudflare.com/generate_204` ожидается `204`, для обычной страницы — `2xx`/`3xx`.

Проверка:

```bash
curl -I https://cp.cloudflare.com/generate_204
```

### Ошибки `connection refused` вызывают частые проверки

Это штатный предохранитель: при `connection refused` группа запускает проверку немедленно, не дожидаясь `max-failed-times`. Если это мешает (например, локальный сервис стабильно отказывает), проверьте, что группа действительно должна обрабатывать этот трафик, и при необходимости направьте такие запросы в `DIRECT`.

## DNS и fake-ip

### fake-ip выдаётся не тем доменам

Проверяйте ответы DNS ядра, а не системного резолвера:

```bash
nslookup example.com 127.0.0.1
```

- **direct-домен получил адрес из `198.18.0.0/16`** — при `fake-ip-filter-mode: route` нет доменного DIRECT-правила: `GEOIP`/`IP-CIDR` на этапе DNS не срабатывают, нужны `GEOSITE`/`RULE-SET`/`DOMAIN-*`. Либо домен доходит до `MATCH` с прокси.
- **проксируемый домен получил реальный IP** — нет catch-all правила на прокси (`MATCH,Proxy`), либо `MATCH` указывает на `DIRECT`, либо домен попал в DIRECT-правило выше.
- **всё получает fake-ip** — режим `route` не включился и остался `blacklist` (проверьте написание и `enhanced-mode: fake-ip`), либо `MATCH` ведёт на прокси.

Остальные режимы и их отличия — на странице [«Fake-IP»](Fake-IP).

## Диагностика

### Проверить конфиг

```bash
mihomo -t -f config.yaml
```

### Смотреть состояние группы

```bash
curl -H "Authorization: Bearer <secret>" http://127.0.0.1:9090/proxies/auto
```

Полезные поля:

| Поле | Где | Что означает |
|---|---|---|
| `now` | все группы | текущий узел |
| `all` | все группы | итоговый список после фильтров |
| `fixed` | url-test, fallback, pool, cascade | закреплённый узел; у `select` его нет — выбранный узел и есть `now` |
| `pool`, `poolSize` | url-test-pool | состав и размер пула |
| `lastGood`, `recovering`, `suspicious` | url-test-pool | последний удачный узел, идёт ли проверка после простоя, узлы ниже подозрительной оценки |
| `dataSilent` | url-test-pool | узлы, которые приняли рукопожатие и замолчали |
| `active`, `lookahead`, `preferFirst` | cascade | активный узел, окно и режим возврата |
| `history` | узел | история проверок |

### Включить подробный лог

```yaml
log-level: debug
```

В логе будут строки вида:

```
ProxyGroup: <name> cascade check probed 3 candidates with 2 alive
ProxyGroup: <name> start quick health check for 10 proxies
ProxyGroup: <name> start full health check for 240 proxies
ProxyGroup: <name> pool is underfilled for 3 quick checks, start full health check
ProxyGroup: <name> candidate hk-1 keeps its place for 5s after a failed dial
ProxyGroup: <name>: hk-1 accepted the handshake and went silent (handshake accepted without an answer), keep it out for 30s
Probe queue: <name> queued 10 probes (0 already in flight)
Probe queue: <name> done: 9 alive, 1 failed in 812ms
```

Это самый быстрый способ понять, почему группа выбрала конкретный узел.

### Проверить один узел

```bash
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/proxies/hk-1/delay?url=https://cp.cloudflare.com/generate_204&timeout=5000&expected=204"
```

Код `200` и поле `delay` — узел жив. `503` — проверка не прошла.

### Проверить группу целиком

```bash
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/group/geo/delay?url=https://cp.cloudflare.com/generate_204&timeout=10000&expected=204"
```

Это собственная проверка группы: у пула — полная проверка (когда URL совпадает с URL группы), у каскада — активный кандидат и окно с игнорированием кулдаунов. У группы снимет ручную фиксацию (кроме `select`) — тест показывает то, что выбрала бы она сама. Проверка, которая уже идёт, не перезапускается: вызов присоединяется к ней, и `timeout` ограничивает только ожидание ответа.

Разница с `/proxies/<name>/delay`: там измеряется одно соединение через группу, с ретраями, — это «сколько стоит маршрут», а не «что видит группа».

## Полезные правила

- Не смешивайте в одной группе узлы с UDP и без него, если не уверены: у `load-balance` `SupportUDP()` всегда `true` без `disable-udp`, у пула — `true`, если UDP умеет хотя бы один член, у каскада — по текущему кандидату.
- Не ставьте `interval` меньше 60 секунд без необходимости: это постоянный трафик на каждую проверку.
- Для сотен узлов используйте [`url-test-pool`](url-test-pool), для длинного приоритетного списка — [`cascade`](cascade).
- Тестовый URL должен быть доступен **изнутри узла**, а не только с вашей машины. Блокируемый адрес даст ложные «все мёртвы».
- После обновления провайдера состав узлов меняется: пул и каскад это заметят и пересоберут состояние, но сохранённый выбор может указывать на исчезнувший узел — группы это переживут, просто выберут другой.
