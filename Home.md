# Прокси-группы mihomo

Это вики форка **[FokySN1K/mihomo](https://github.com/FokySN1K/mihomo)** — форка [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo).

Здесь разобраны все типы `proxy-groups`: за что они отвечают, как устроены внутри, какие параметры принимают и как их настраивать. Всё описание сверено с исходным кодом (`adapter/outboundgroup/`), а не с общими представлениями о Clash.

## Типы групп

| `type` | Что делает | Когда выбирать | Статус |
|---|---|---|---|
| [`select`](select) | узел выбирает пользователь вручную | главная группа, ручное управление | штатный |
| [`url-test`](url-test) | автоматически самый быстрый узел по задержке | простой автовыбор | штатный |
| [`fallback`](fallback) | первый живой узел в порядке `proxies` | приоритетный список | штатный |
| [`load-balance`](load-balance) | распределяет соединения между узлами (`consistent-hashing`, `round-robin`, `sticky-sessions`) | много параллельных загрузок | штатный |
| [`url-test-pool`](url-test-pool) | держит пул из N самых быстрых узлов, проверяя только его | много узлов, экономия на проверках | **только форк** |
| [`cascade`](cascade) | приоритетный failover с окном `lookahead` и ретраями внутри соединения | длинный приоритетный список, дешёвый мониторинг | **только форк** |

Тип `relay` удалён: группа с `type: relay` теперь возвращает ошибку `The group [X] with relay type was removed, please using dialer-proxy instead`. Цепочку прокси задавайте параметром `dialer-proxy` на самом прокси.

## Что добавлено в этом форке

- `type: url-test-pool` — пул из `pool-size` лучших узлов. Быстрые проверки тестируют только пул, полные — всех кандидатов, по ним пул пересобирается.
- `type: cascade` — строгий приоритет с проверкой только активного узла и следующих `lookahead` кандидатов; неудачные узлы временно понижаются; одно соединение может перебрать несколько кандидатов.
- `hash-key: in-user` у `load-balance` — привязка хеша к авторизованному пользователю входящего соединения, а не к адресу назначения.
- `use-position` — позволяет вставить узлы proxy-provider'а между «своими» узлами группы.
- Общая [очередь проб](Health-Checks) с лимитом `probe-concurrency` (`40` по умолчанию, максимум `64`): проверки всех групп больше не складываются в одну большую волну рукопожатий. Стартовые проверки холодных пулов идут волнами: `probe-order: sequential` (по умолчанию) уважает `ordered` у пула, `parallel` запускает все сразу.
- [Репутация узлов](Reputation) — долгая оценка того, как узел вёз реальный трафик; её читает пул при холодном старте, разогреве и прореживании. Включается `profile: store-reputation: true`.
- [Data-plane failover](Data-Plane-Failover) — наблюдатель за первым ответом узла: узел, который принял рукопожатие и замолчал, закрывается по сторожу и уходит из выбора, хотя проба на тестовый URL остаётся зелёной.
- `fake-ip-filter-mode: route` — DNS-решение по живым `rules:`: `DIRECT`-домены получают реальный IP, проксируемые — fake-ip. Второй список поддерживать не нужно — [подробнее](Fake-IP).
- [DNS-failover](DNS-Failover) — сбойный резолвер уходит из ротации (`nameserver-max-fails`, `nameserver-cooldown`), а `fallback-hedge-delay` запускает резервный список, не дожидаясь пятисекундного таймаута молчащего сервера.
- `fragment` у `vless`/`trojan` — разбиение TLS ClientHello на маленькие рекорды, и `reality-opts.support-x25519mlkem768` — пост-квантовый key share в REALITY (включён по умолчанию). Как включить — [«Новые опции»](Fork-Options).
- Умный разогрев и защита от отказов у пула: разогрев по репутации, canary-пробы, растягивание интервалов при полном отказе, обработка смены сети и обновления подписки.
- Пин в `url-test-pool` — решение, а не приоритет: закреплённый узел держит маршрут, даже когда проверка пометила его мёртвым или подозрительным, а `fixedActive` и `nowReason` объясняют в API, что происходит с маршрутом.
- У каскада: `prefer-first` (по умолчанию `true`), `attempt-timeout`, `switch-grace`, grace-повторы для вложенных пулов и эскалация частых cut'ов.
- Единый бюджет соединения: `dial-timeout`/`dial-retry-limit` на группах больше не работают, бюджет задаёт туннель (`5` с, до `10` попыток). Вместо них у пула и каскада есть `attempt-timeout`.

Новые типы появились в ветках `Alpha` и `flclash-core`, начиная с `v1.0.2`. В апстриме `MetaCubeX/mihomo` их нет: конфиг с `url-test-pool`, `cascade`, `use-position` или `hash-key: in-user` там не загрузится.

## Быстрый старт

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - auto
      - DIRECT

  - name: auto
    type: url-test
    proxies:
      - hk-1
      - sg-1
      - jp-1
    url: https://cp.cloudflare.com/generate_204
    interval: 300
    tolerance: 150
```

Правило направляет трафик в группу:

```yaml
rules:
  - MATCH,Proxy
```

## Как читать эту вики

1. [Как ядро собирает группы](Core) — путь от YAML до соединения и общая карта механизмов. Начинать стоит с неё.
2. [Как ядро проверяет узлы](Health-Checks) — одна проба, общая очередь, расписание и предохранители.
3. [Репутация узлов](Reputation) — как ядро помнит, какие узлы возили трафик.
4. [Data-plane failover](Data-Plane-Failover) — почему успешный `DialContext` ещё не значит, что узел везёт поток.
5. [Общие параметры](Common-Options) — то, что работает у всех групп: `filter`, `use`, `interval`, `lazy`, `expected-status`, `empty-fallback` и так далее.
6. [Fake-IP](Fake-IP) — кому ядро выдаёт поддельный адрес и как включить режим `route`.
7. [DNS-failover](DNS-Failover) — учёт отказов резолверов и ранний запуск `fallback` вместо ожидания таймаута.
8. [Новые опции](Fork-Options) — остальные ключи форка с готовыми блоками YAML.
9. Страница нужного типа — алгоритм выбора узла и специфичные параметры.
10. [Готовые примеры](Examples) — полный список присваиваемых параметров с дефолтами и матрицей применимости, а также целые конфиги.
11. [Типичные ошибки](Troubleshooting) — сообщения при загрузке и способы проверки.

## Проверка конфига

Перед перезапуском ядра проверяйте файл:

```bash
mihomo -t -f config.yaml
```

Флаг `-t` только парсит конфигурацию и завершает работу, ничего не запуская.

## Управление через API

При включённом `external-controller` группы доступны по REST API:

```bash
# все группы и узлы
curl -H "Authorization: Bearer <secret>" http://127.0.0.1:9090/proxies

# состояние одной группы: now, all, fixed (у select — только now), nowReason / pool / active
curl -H "Authorization: Bearer <secret>" http://127.0.0.1:9090/proxies/Proxy

# выбрать узел в группе
curl -X PUT -H "Authorization: Bearer <secret>" \
  -d '{"name":"hk-1"}' http://127.0.0.1:9090/proxies/Proxy

# снять фиксацию и вернуть автовыбор (у select и load-balance — 400)
curl -X DELETE -H "Authorization: Bearer <secret>" http://127.0.0.1:9090/proxies/auto

# разовая проверка задержки
curl -H "Authorization: Bearer <secret>" \
  "http://127.0.0.1:9090/proxies/Proxy/delay?url=https://cp.cloudflare.com/generate_204&timeout=5000&expected=204"
```

## Оглавление

- [Как ядро собирает группы](Core)
- [Как ядро проверяет узлы](Health-Checks)
- [Репутация узлов](Reputation)
- [Data-plane failover](Data-Plane-Failover)
- [Общие параметры](Common-Options)
- [Fake-IP и режим route](Fake-IP)
- [DNS-failover](DNS-Failover)
- [Новые опции: как включить](Fork-Options)
- [select — ручной выбор](select)
- [url-test — самый быстрый узел](url-test)
- [fallback — первый живой](fallback)
- [load-balance — распределение нагрузки](load-balance)
- [url-test-pool — пул быстрых узлов](url-test-pool)
- [cascade — приоритетный failover](cascade)
- [Примеры конфигов](Examples)
- [Типичные ошибки](Troubleshooting)
