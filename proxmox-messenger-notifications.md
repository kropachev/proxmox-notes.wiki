# Уведомления Proxmox VE в мессенджер

> ⚠️ Внимание! Боты в max доступны только организациям, ИП или самозанятым, кроме этого будет необходим сайт с HTTPS для прохождения модерации, а еще на хосте нужно будет поставить сертификаты минцифры. Я предупредил.  
В telegram все просто.

Proxmox VE умеет присылать уведомления о бэкапах, обновлениях, ошибках и других событиях.

Удобнее всего получать их в мессенджер. В Proxmox VE есть универсальный **Notification framework** с **Webhook**, и через него можно достучаться до Bot API любого мессенджера, у которого есть HTTPS-endpoint для отправки сообщений.

Ниже - настройка на примере двух мессенджеров:

- **Telegram** - основной вариант, доступный почти всем: бот создается за 5 минут у `@BotFather`.
- **Max** - альтернатива для тех, кому приходится использовать альтернативный мессенджер. Порог входа выше: нужен статус самозанятого/ИП и HTTPS-сайт.

Оба таргета можно создать одновременно и слать уведомления параллельно - Proxmox спокойно рассылает одно событие в несколько webhook-ов сразу.

## Как устроены уведомления в Proxmox

Прежде чем начнем жать кнопки, пару слов о терминах:

- **Notification Target** - куда отправлять (SMTP, Sendmail, Gotify, Webhook).
- **Notification Matcher** - что именно и по какому условию отправлять в конкретную цель. Матчеры фильтруют события по метаданным: `severity=error`, `type=vzdump`, `hostname=pve1` и т.п.

По умолчанию есть один таргет `mail-to-root` и один матчер `default-matcher`, который шлет все подряд в этот таргет. Мы добавим свой webhook-таргет (или два) и привяжем его к матчеру.

⚠️ `mail-to-root` из коробки шлет письма локальному `root@localhost` через `/usr/sbin/sendmail` - то есть они попадают в локальный ящик хоста (`/var/mail/root`), а не на вашу почту в условном Gmail. Чтобы `mail-to-root` реально доставлял письма наружу, нужно либо настроить `postfix` как SMTP-релей, либо завести отдельный **SMTP notification target** с параметрами вашего почтового провайдера. Это отдельная задача, здесь ее не разбираем - фокус на webhook в мессенджер.

## Что нам понадобится

Для каждого мессенджера нужны две вещи:
- `token` - токен бота выдается `@BotFather` в Telegram или в личном кабинете разработчика Max.
- `chat_id` - идентификатор чата, куда бот будет писать.

Если бота еще нет:
- Telegram - [Создание бота в Telegram](extra-telegram-bot-creation).
- Max - [Создание бота в Max](extra-max-bot-creation).

Дальнейшее описание предполагает, что токен и `chat_id` для нужного мессенджера уже на руках.

## Настройка Webhook в Proxmox

Заходим в веб-интерфейс: **Datacenter - Notifications - Notification Targets - Add - Webhook**. Можно создать один из вариантов, а можно оба - тогда таргеты будут работать параллельно.

### Вариант Telegram

| Поле | Значение |
|------|----------|
| Endpoint Name | `telegram` |
| Method | `POST` |
| URL | `https://api.telegram.org/bot{{ secrets.token }}/sendMessage` |

**Headers:**

| Ключ | Значение |
|------|----------|
| `Content-Type` | `application/json` |

**Body:**

```json
{
  "chat_id": "{{ secrets.chat_id }}",
  "text": "⚠️PVE {{ severity }} Notification⚠️\n\nTitle: {{ title }}\nHost: {{ fields.hostname }}\nType: {{ fields.type }}\nJob ID: {{ fields.jobid }}\n\nMessage: {{ escape message }}"
}
```

**Secrets:**

| Ключ | Значение |
|------|----------|
| `token` | Токен из BotFather |
| `chat_id` | ID из ответа `getUpdates` |

<details>
<summary>Пример настроек Telegram</summary>

   ![Notification Target Telegram](images/proxmox-notification-target-telegram.png)

</details>

### Вариант Max

| Поле | Значение |
|------|----------|
| Endpoint Name | `max` |
| Method | `POST` |
| URL | `https://platform-api2.max.ru/messages?chat_id={{ secrets.chat_id }}` |

**Headers:**

| Ключ | Значение |
|------|----------|
| `Content-Type` | `application/json` |
| `Authorization` | `{{ secrets.token }}` |

⚠️ `Authorization` в Max - именно сам токен, без префикса `Bearer`.

**Body:**

```json
{
  "text": "⚠️PVE {{ severity }} Notification⚠️\n\nTitle: {{ title }}\nHost: {{ fields.hostname }}\nType: {{ fields.type }}\nJob ID: {{ fields.jobid }}\n\nMessage: {{ escape message }}"
}
```

`chat_id` в Max уходит в параметр URL, а не в тело - это единственное существенное отличие в шаблоне сообщения.

**Secrets:**

| Ключ | Значение |
|------|----------|
| `token` | Токен из личного кабинета Max |
| `chat_id` | ID диалога с ботом |

<details>
<summary>Пример настроек Max</summary>

   ![Notification Target Max](images/proxmox-notification-target-max.png)

</details>

### Общие поля для обоих вариантов

Доступные Handlebars-переменные (одинаковы для любого таргета):

- `{{ title }}` - краткий заголовок события (например, `vzdump backup status (pve1.local): backup successful`);
- `{{ message }}` - полный текст (лог задания vzdump, стек ошибки и т.п.);
- `{{ severity }}` - `info`, `notice`, `warning`, `error`, `unknown`;
- `{{ timestamp }}` - Unix-время события;
- `{{ fields.hostname }}` - имя узла;
- `{{ fields.type }}` - тип события (`vzdump`, `package-updates`, `replication`, `system-mail`);
- `{{ fields.jobid }}` / `{{ fields.vmid }}` / `{{ fields.user }}` / `{{ fields.starttime }}` / `{{ fields.endtime }}` - метаданные конкретных типов событий;
- `{{ secrets.<name> }}` - подстановка секретов (работает и в URL, и в Body, и в Headers);
- хелпер `{{ escape ... }}` - JSON-экранирование кавычек, переносов строк и обратных слэшей. Обязателен для `message`, где может быть что угодно из логов `vzdump`.

## Тест

В списке таргетов выделяем нужный (`telegram` или `max`) и жмем **Test** - Proxmox отправит тестовое сообщение с `severity=info`. Через пару секунд должно прилететь в мессенджер.

Частые ошибки:

| Симптом | Причина |
|---------|---------|
| Telegram: `Unauthorized` | Неверный токен в `secrets.token` |
| Telegram: `chat not found` | Неверный `chat_id` или вы не жали `/start` у бота |
| Max: `401 Unauthorized` | Неверный токен, либо забыли заголовок `Authorization` |
| Max: `chat not found` | Бот еще не получал сообщений от пользователя - нужно написать ему что-нибудь и повторить |
| Max: `native-tls: certificate verify failed: unable to get local issuer certificate` | На хосте нет корневого сертификата НУЦ Минцифры, которым подписан `platform-api2.max.ru`. См. раздел ниже. |
| `Bad Request: message is too long` | Превышен лимит текста (4096 Telegram / 4000 Max) |

## Доверие к CA Минцифры на хосте Proxmox

Актуально только для варианта Max: `platform-api2.max.ru` подписан сертификатом Минцифры, а его в стандартном `ca-certificates` Proxmox/Debian нет.

Простой способ - добавить корневой и промежуточный сертификаты в системный trust store принимая все связанные с этим риски. 

На хосте Proxmox под root выполняем:
```bash
cd /usr/local/share/ca-certificates/
wget https://gu-st.ru/content/lending/russian_trusted_root_ca_pem.crt -O russian_trusted_root_ca.crt
wget https://gu-st.ru/content/lending/russian_trusted_sub_ca_pem.crt  -O russian_trusted_sub_ca.crt
update-ca-certificates
```

⚠️ **Осознавайте последствия.** После этих команд весь хост Proxmox - не только процесс уведомлений, но и `curl`, `wget`, `apt` и любой другой процесс, читающий системный trust store, - будет **безусловно доверять любому сертификату**, подписанному НУЦ Минцифры, для любого домена. Популярные браузеры специально не включают этот УЦ в свои trust store именно из-за возможности выпуска rogue-сертификатов на произвольные домены. Для дома с уведомлениями вида "бэкап 100 успешно" это обычно приемлемый компромисс. Для рабочего сервера с чувствительным трафиком лучше поднять локальный HTTPS-прокси, доверяющий Минцифры только внутри себя, - но это уже отдельная задача за рамками этой статьи.

## Какие события шлет Proxmox

Notification framework пересылает только события самого Proxmox. Всего их шесть, вот полный список из [официальной документации](https://pve.proxmox.com/pve-docs/chapter-notifications.html):

| `fields.type` | Когда эмитится | Severity |
|--|--|--|
| `package-updates` | Демон `pve-daily-update` обнаружил **новые доступные** пакеты (не факт `apt upgrade`, а сам факт что есть что обновлять) | `info` |
| `vzdump` | Задание бэкапа завершилось успешно | `info` |
| `vzdump` | Задание бэкапа упало | `error` |
| `replication` | Job storage replication упал | `error` |
| `fencing` | Fence-событие в HA-кластере | `error` |
| `system-mail` | Локальные системные письма (крон, `mdadm`, `smartd`, `postfix aliases root@...`) - попадают во framework через `sendmail` | `unknown` |

Под "локальными системными письмами" имеются в виду письма, которые Unix-утилиты (`cron`, `smartd`, `mdadm`, `apt/unattended-upgrades` и т.п.) шлют на `root@localhost` через `/usr/sbin/sendmail` - Proxmox их перехватывает и заворачивает во framework как `system-mail`. 

⚠️ Чего в этом списке нет и что через webhook в мессенджер не отправится:
- Перезагрузка или падение хоста Proxmox.
- Старт/остановка/создание/удаление VM или контейнера.
- Логин-фейлы в веб-интерфейсе.

Для "настоящего" мониторинга состояния хостов и гостей поверх этого лучше поднимать Zabbix - Proxmox notification framework на такую роль не претендует. 

## Notification Matcher

Таргет создан, но пока никем не используется. Идем в **Datacenter - Notifications - Notification Matchers**, выделяем `default-matcher` - **Edit** - вкладка **Targets to notify** - отмечаем `telegram`, `max` или оба сразу. А mail-to-root отключить.

⚠️ Если отметить оба таргета в одном матчере - каждое событие уйдет и туда, и туда. Это самый простой способ дублировать уведомления в оба мессенджера. Если хочется разделить (например, `error` в Max, все остальное в Telegram) - заведите два отдельных матчера с разными фильтрами и разными таргетами.

Если хочется получать в мессенджер только критичные события, создаем отдельный матчер. На вкладке **Match Rules** доступны:

- **Match severity** - `info`, `notice`, `warning`, `error`, `unknown`.
- **Match field** - фильтр по метаданным события:
  - `type=vzdump` - только уведомления о бэкапах,
  - `type=package-updates` - только про обновления пакетов,
  - `type=replication` - про репликацию хранилищ,
  - `hostname=pve1` - только с конкретной ноды.
- **Match calendar** - расписание.

Правила комбинируются через **Match all / Match any** на вкладке **General**.

⚠️ По умолчанию `default-matcher` идет с режимом **Match all** и **без единого правила**. Пустое И считается истинным - поэтому в такой конфигурации через матчер проходят **все** события, включая `info` и `notice`.

## Итог

- Один webhook-таргет закрывает потребность в уведомлениях без сторонних скриптов и cron.
- POST с `Content-Type: application/json` - самый предсказуемый вариант: длина сообщения ограничена только лимитом мессенджера, спецсимволы обрабатываются `escape`.
- Секреты не светятся в UI и не утекают через `pveproxy`; у каждого таргета свой набор.