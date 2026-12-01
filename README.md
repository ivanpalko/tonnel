# Gordafarid Proxy

Учебный проект: свой зашифрованный SOCKS5-прокси.
На Linux-сервере работает Gordafarid-сервер, на компьютере пользователя —
клиент, который поднимает локальный SOCKS5 и туннелирует трафик через сервер.

Схема:

    Ваш браузер / curl
        → SOCKS5 127.0.0.1:8080 (клиент на вашем компьютере)
        → зашифрованный туннель
        → сервер Gordafarid (Linux, порт 9090)
        → интернет

## Структура репозитория

    Gordafarid/
    ├── cmd/
    │   ├── server/            # серверная часть
    │   │   ├── gordafarid-server(.exe)
    │   │   └── config.toml
    │   └── client/            # клиентская часть
    │       ├── gordafarid-client(.exe)
    │       └── config.toml
    ├── start-client.bat       # запуск клиента на Windows одним кликом
    └── README.md

## Требования

- Сервер: любой Linux (Ubuntu/Debian/CentOS), root или sudo
- Клиент: Windows 7+ (или любой Linux/macOS)
- Для сборки из исходников: Go 1.20+

---

## 1. Сервер (Linux)

### Установка

```bash
git clone <адрес вашего репозитория>.git
cd Gordafarid/cmd/server
```

Вариант А — собрать из исходников:

```bash
go build -o gordafarid-server .
```

Вариант Б — скачать готовый релиз со страницы Releases репозитория
и положить бинарник в `cmd/server/`.

### Конфиг сервера

Файл `cmd/server/config.toml`:

```toml
[server]
address = "0.0.0.0:9090"
initPassword = "00000000000000000000000000000000"
```

- `0.0.0.0` — слушать на всех интерфейсах (чтобы клиент мог подключиться извне).
- `initPassword` — общий секрет клиента и сервера. **Смените на свой**: ровно
  32 символа, одинаковый в конфиге сервера и клиента.

### Автозапуск через systemd

Создаём юнит одной командой:

```bash
sudo tee /etc/systemd/system/gordafarid-server.service > /dev/null <<'EOF'
[Unit]
Description=Gordafarid Server
After=network.target

[Service]
WorkingDirectory=/opt/Gordafarid/cmd/server
ExecStart=/opt/Gordafarid/cmd/server/gordafarid-server -config config.toml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Поправьте пути под то, куда вы склонировали проект (в примере — `/opt/Gordafarid`).
Если проект лежит в `/root/Gordafarid`, замените `/opt/Gordafarid` на `/root/Gordafarid`.

Запуск:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gordafarid-server
systemctl status gordafarid-server     # должно быть active (running)
```

### Файрвол

Ubuntu/Debian (ufw):

```bash
sudo ufw allow 9090/tcp
```

CentOS/RHEL (firewalld):

```bash
sudo firewall-cmd --permanent --add-port=9090/tcp
sudo firewall-cmd --reload
```

Если используется iptables (политика INPUT — DROP, правило нужно ДО закрывающего):

```bash
sudo iptables -I INPUT 1 -p tcp --dport 9090 -j ACCEPT
sudo iptables-save | sudo tee /etc/iptables/rules.v4   # сохранение
```

Если политика INPUT — ACCEPT и явного DROP нет, порт 9090 уже открыт,
добавлять правило не нужно.

Если сервер у хостера — проверьте также панель хостинга: там тоже может
потребоваться разрешить входящий TCP 9090.

### Проверка, что сервер слушает

```bash
ss -tlnp | grep 9090
# должно быть 0.0.0.0:9090 и процесс gordafarid-server
```

Если порт занят («address already in use») — скорее всего, остался старый
процесс, запущенный вручную. Тогда:

```bash
sudo pkill -f gordafarid-server
sudo systemctl restart gordafarid-server
```

Если сервис падает и непонятно почему — смотрите лог:

```bash
journalctl -u gordafarid-server -n 50 --no-pager
```

---

## 2. Клиент (Windows)

### Установка

```bash
git clone <адрес вашего репозитория>.git
cd Gordafarid
```

Сборка (если нет готового релиза):

```bat
cd cmd\client
go build -o gordafarid-client.exe .
```

### Конфиг клиента

Файл `cmd/client/config.toml`:

```toml
[server]
address = "IP_СЕРВЕРА:9090"        # реальный IP вашего Linux-сервера
initPassword = "00000000000000000000000000000000"

[client]
address = "127.0.0.1:8080"         # локальный SOCKS5
username = "userZZA"
password = "ZZA"
```

Внимание: не оставляйте `127.0.0.1:9090` в секции `[server]` —
иначе клиент будет подключаться сам к себе.

### Запуск одним кликом

В корне проекта лежит `start-client.bat`. При двойном клике он:

1. переходит в свою папку (где бы ни лежал проект);
2. запускает клиента с его конфигом;
3. держит окно открытым, чтобы видеть логи.

Содержимое bat-файла:

```bat
@echo off
rem Gordafarid client launcher
cd /d "%~dp0cmd\client"

if not exist gordafarid-client.exe (
    echo [ERROR] gordafarid-client.exe not found.
    echo Build it first:  go build -o gordafarid-client.exe .
    pause
    exit /b 1
)

echo Starting Gordafarid client...
echo Local SOCKS5: 127.0.0.1:8080
echo To stop: close this window or press Ctrl+C.
gordafarid-client.exe -config config.toml
pause
```

Как это работает: `%~dp0` — путь к папке, где лежит сам bat-файл.
Поэтому батник работает из любого места, если он в корне проекта,
а exe и конфиг — в `cmd\client`.

### Проверка

В любом новом окне cmd/PowerShell:

```bat
curl --socks5-hostname 127.0.0.1:8080 --proxy-user userZZA:ZZA -v https://example.com
```

Увидели `HTTP/1.1 200 OK` — всё работает.

---

## 3. Настройка Firefox

1. Откройте **Настройки → Основные → Параметры сети → Настроить…**
2. Выберите **Ручная настройка прокси**:
   - SOCKS-хост: `127.0.0.1`
   - Порт: `8080`
   - Тип: **SOCKS v5**
   - Отметьте «Также использовать этот прокси для HTTPS»
   - (опционально) «Отправлять DNS-запросы через SOCKS5» — чтобы домены
     тоже резолвились через сервер
3. В поле «Исключения» можно перечислить сайты, ходящие мимо прокси.
4. При первом запросе Firefox спросит логин/пароль прокси:
   `userZZA` / `ZZA`.

Отключить прокси: там же выбрать «Без прокси».
Проверить, что работает: откройте `https://2ip.ru` — должен показаться IP
вашего сервера.

---

## 4. Частые проблемы

| Симптом | Причина | Решение |
|---|---|---|
| curl висит и не отвечает | сервер недоступен, закрыт порт | проверьте `ss -tlnp` на сервере, файрвол и панель хостинга |
| `bind: address already in use` | порт занят старым процессом | `pkill -f gordafarid-server`, потом restart сервиса |
| ошибка авторизации | не совпадает `initPassword` | сравните конфиги сервера и клиента |
| клиент сразу закрывается | не найден exe или конфиг | запустите bat-файл и посмотрите текст ошибки |

---

## 5. Безопасность

- `initPassword` — секрет туннеля: одинаковый на сервере и клиенте, 32 символа.
  Не публикуйте реальный пароль в публичном репозитории.
- SOCKS-учётка (`userZZA`/`ZZA`) — локальная, наружу не уходит.
- Порт 9090 открыт для всех: протокол зашифрованный и без пароля не пустит,
  но при желании можно ограничить доступ своим IP через iptables/ufw.
