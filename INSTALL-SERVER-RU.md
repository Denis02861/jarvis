# Jarvis на своём сервере (DigitalOcean) — инструкция по-русски

> Форк [vierisid/jarvis](https://github.com/vierisid/jarvis). Добавлены только русские инструкции,
> код не менялся. Установка на MacBook — в [INSTALL-RU.md](INSTALL-RU.md).

Зачем сервер: на маке Jarvis работает, пока мак включён. На сервере «мозг» живёт круглосуточно,
бот в Telegram отвечает всегда, автоматизации идут по расписанию. Мак подключается к серверу
через программу Jarvis, когда нужен браузер и файлы.

Ставим через Docker, за HTTPS-прокси Caddy. Займёт 30–40 минут.

---

## Что понадобится

- Аккаунт DigitalOcean. Оплата — зарубежная карта или PayPal.
- Домен, в котором можно добавить запись DNS. Например, поддомен `jarvis.твой-домен.ru`.
- Ключ модели: OpenRouter или OpenAI.
- MacBook с Терминалом.

Ниже везде `jarvis.example.ru` — замени на свой поддомен.

---

## Шаг 1. Создать сервер (Droplet)

DigitalOcean → **Create → Droplets**:

- **Image:** Ubuntu 24.04 LTS
- **Region:** Frankfurt или Amsterdam
- **Size:** Basic, **минимум 2 ГБ памяти**, спокойнее 4 ГБ.
  У разработчиков требований нет, это оценка: внутри работают «мозг» и движок автоматизаций.
- **Authentication:** SSH-ключ (надёжнее) или пароль.

Запиши IP-адрес сервера.

## Шаг 2. Направить домен на сервер

У того, кто держит DNS твоего домена, добавь запись:

| Тип | Имя | Значение |
|---|---|---|
| A | `jarvis` | IP сервера |

Запись начинает работать от нескольких минут до часа.
Проверка на маке: `ping jarvis.example.ru` должен показать IP сервера.

## Шаг 3. Зайти на сервер и подготовить его

```bash
ssh root@IP_СЕРВЕРА
```

Обновление и защита (открыты только SSH и HTTPS):

```bash
apt update && apt upgrade -y
ufw allow OpenSSH
ufw allow 80
ufw allow 443
ufw --force enable
```

## Шаг 4. Поставить Docker

```bash
curl -fsSL https://get.docker.com | sh
```

## Шаг 5. Запустить Jarvis

Замени домен в строке `JARVIS_PUBLIC_URL` на свой. Адрес должен быть указан **до** подключения мака:
он зашивается в код подключения.

```bash
docker run -d --name jarvis \
  --restart unless-stopped \
  -p 127.0.0.1:3142:3142 \
  -v jarvis-data:/data \
  -e JARVIS_PUBLIC_URL=https://jarvis.example.ru \
  -e JARVIS_TELEMETRY=0 \
  ghcr.io/vierisid/jarvis:latest
```

Что здесь важно:
- `127.0.0.1:3142` — Jarvis слушает только внутри сервера, из интернета к нему напрямую не попасть.
- `jarvis-data` — вся память и настройки, переживают обновления.
- `JARVIS_TELEMETRY=0` — не слать статистику разработчикам.
- `--restart unless-stopped` — сам поднимется после перезагрузки сервера.

Проверка: `docker logs --tail 30 jarvis` — в журнале не должно быть ошибок.

## Шаг 6. HTTPS через Caddy

Caddy сам получит бесплатный сертификат.

```bash
apt install -y caddy
```

Если пакет не нашёлся — поставь по инструкции с <https://caddyserver.com/docs/install> (раздел Debian/Ubuntu).

Открой настройки Caddy:

```bash
nano /etc/caddy/Caddyfile
```

Удали всё и вставь (домен свой):

```
jarvis.example.ru {
    reverse_proxy 127.0.0.1:3142
}
```

Сохрани: Ctrl + O, Enter, Ctrl + X. Применить:

```bash
systemctl reload caddy
```

Проверка в браузере: `https://jarvis.example.ru/health` должен открыться с замком.

## Шаг 7. Подключить MacBook

На сервере:

```bash
docker exec jarvis jarvis enroll "macbook"
```

Скопируй **код подключения** и никому не показывай.

На маке: скачай программу <https://usejarvis.dev/download/>, открой, вставь код.
Откроется панель управления — уже через твой сервер.

## Шаг 8. Настройка

Дальше как на маке — [INSTALL-RU.md](INSTALL-RU.md), шаги 4–6:
модель и ключ, Telegram (токен от @BotFather и свой ID первым в списке), права Authority.

Telegram работает без дополнительных настроек сервера: бот сам забирает сообщения.

---

## Обслуживание

| Что | Команда на сервере |
|---|---|
| Работает ли | `docker exec jarvis jarvis status` |
| Журнал | `docker logs -f jarvis` (выход — Ctrl + C) |
| Перезапуск | `docker restart jarvis` |
| Подключённые устройства | `docker exec jarvis jarvis sidecars list` |
| Отключить устройство | `docker exec jarvis jarvis revoke ID` |

### Обновление

```bash
docker pull ghcr.io/vierisid/jarvis:latest
docker stop jarvis && docker rm jarvis
```

И снова команда из шага 5. Данные в `jarvis-data` сохраняются.

### Резервная копия

```bash
docker exec jarvis jarvis export --out /data/jarvis-backup.tar
docker cp jarvis:/data/jarvis-backup.tar ./jarvis-backup.tar
```

В копии твои ключи. Храни её приватно, в публичные места не клади.

DigitalOcean также умеет делать снимки всего сервера: **Droplet → Backups**, платно.

---

## Если что-то не так

- **Программа на маке не подключается, 401.** Код выпущен до того, как был указан домен, или домен
  в шаге 5 с опечаткой. Исправь домен, перезапусти контейнер (шаги «Обновление» + шаг 5) и выпусти
  новый код: `docker exec jarvis jarvis enroll "macbook" --rotate`.
- **`/health` не открывается.** Проверь, что DNS указывает на сервер (шаг 2) и Caddy работает:
  `systemctl status caddy`.
- **Не трогай порт 3142 в настройках защиты.** Открывать его наружу нельзя: панель управления будет
  видна без шифрования.

## Лицензия коротко

Для себя и своего бизнеса — можно. Продавать как услугу другим или ставить клиентам за деньги —
**нельзя** (Jarvis Source Available License 2.0, раздел 4).
