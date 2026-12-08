# Учебный стенд HTTP и HTTPS

Один маршрут FastAPI, `GET /`, возвращает строку `HTTPS lab: hello`. Uvicorn запускает этот сайт на двух локальных портах. Так можно менять наличие TLS при сравнении, сохраняя маршрут, тело ответа и версию HTTP/1.1.

- [Отчёт Word](report/https-lab-report.docx) содержит теорию, методику и результаты испытаний.
- [Готовый захват Wireshark](captures/localhost-http-https.pcapng) содержит два соединения. К нему приложены диаграммы [HTTP](captures/http-flow.txt) и [HTTPS](captures/https-flow.txt).
- Для самостоятельного опыта пройди шаги 1–5. Шаг 6 пригодится для сравнения серверных ключей.

## 1. Подготовить окружение

На Linux понадобятся Python, OpenSSL 3, curl и Wireshark с доступом к захвату на интерфейсе `lo`. Для проверки цепочки в браузере используй Firefox. Контрольный запуск выполнен с Python 3.12, FastAPI 0.165.2 и Uvicorn 0.56.0.

Команды ниже запускаются в каталоге с `main.py`. В каждом новом терминале сначала выполни `cd ~/Projects/diploma`.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## 2. Выпустить корневой и серверный сертификаты

Корневой сертификат `root.crt` создаёт точку доверия на стороне клиента. Закрытым ключом `root.key` подписывается отдельный сертификат сайта `server.crt`. Сервер предъявляет его при установлении TLS и подтверждает владение ключом `server.key`. Под «4000» в задании принято значение RSA 4096 бит.

В новом экземпляре стенда начни с пустого каталога `.pki`. Повторный выпуск корневого CA изменит точку доверия, поэтому клиентам потребуется импортировать новый `root.crt`.

```bash
umask 077
mkdir .pki

openssl req -x509 -newkey rsa:4096 -noenc -sha256 -days 365 \
  -subj '/CN=HTTPS Lab Root' -keyout .pki/root.key -out .pki/root.crt \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'
```

`pathlen:0` ограничивает учебную цепочку прямой выдачей конечных сертификатов. Поле SAN в серверном сертификате задаёт имя, по которому клиент проверяет сайт. Файл CSR содержит открытый ключ и запрос на выпуск сертификата. [Расширения X.509 в OpenSSL](https://docs.openssl.org/3.6/man5/x509v3_config/).

```bash
openssl req -new -newkey rsa:4096 -noenc -subj '/CN=localhost' \
  -keyout .pki/server.key -out .pki/server.csr

cat > .pki/server.ext <<'CONFIG'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:localhost
authorityKeyIdentifier=keyid:always
CONFIG

openssl x509 -req -in .pki/server.csr -CA .pki/root.crt -CAkey .pki/root.key \
  -CAcreateserial -sha256 -days 30 -extfile .pki/server.ext -out .pki/server.crt

openssl verify -x509_strict -CAfile .pki/root.crt -purpose sslserver \
  -verify_hostname localhost .pki/server.crt
```

Ожидаемый вывод проверки — `.pki/server.crt: OK`. В клиент и браузер передаётся публичный `root.crt`. Закрытые ключи и другие локальные файлы остаются в `.pki`.

## 3. Запустить сайт и проверить оба адреса

Первый терминал запускает открытый HTTP.

```bash
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8080
```

Второй терминал запускает тот же сайт с TLS. Uvicorn использует серверную пару `.crt` и `.key`. [Параметры HTTPS в Uvicorn](https://uvicorn.dev/settings/#https).

```bash
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8443 \
  --ssl-certfile .pki/server.crt --ssl-keyfile .pki/server.key
```

Третий терминал выполняет проверки. Первая команда обращается к HTTP. Вторая проверяет HTTPS с обычным хранилищем доверия и в новом окружении завершается ошибкой неизвестного издателя. Третья передаёт учебный корень и ограничивает соединение TLS 1.3. Успешные запросы возвращают одинаковый текст.

```bash
curl http://localhost:8080/ - 200
curl https://localhost:8443/ - ошибка - неизвестный сертификат
curl --cacert .pki/root.crt https://localhost:8443/ - 200
curl --cacert .pki/root.crt https:127.0.0.1//:8443/ - ошибка, тк неизвестное имя 
```

## 4. Сравнить временные диаграммы в Wireshark

1. Открой интерфейс `lo` и задай фильтр захвата `tcp port 8080 or tcp port 8443`.
2. Выполни первый и третий запросы из шага 3. Они откроют по одному новому TCP-соединению.
3. Останови захват. Задай фильтр отображения `tcp.port == 8080`. Для HTTPS используй `tcp.port == 8443`.
4. Если Wireshark показывает только TCP, открой **Analyze → Decode As…** и назначь HTTP порту 8080 и TLS порту 8443.
5. Для каждого фильтра открой **Statistics → Flow Graph**. Включи **Limit to display filter**. В графе стрелки обозначают направление передачи, значения слева показывают время. [Руководство Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/ChStatFlowGraph.html).

В открытом потоке после установки TCP видны `GET /` и `200 OK`. В защищённом потоке между установкой TCP и запросом идут `ClientHello` и `ServerHello`, затем зашифрованные сообщения. В готовом захвате 29 кадров. Для сравнения интервалов отсчитывай время отдельно от первого SYN каждого потока. Один запуск на loopback показывает последовательность и интервалы этого опыта.

Чтобы увидеть HTTP внутри своего TLS-сеанса, можно повторить HTTPS-запрос с журналом ключей. Для этого запусти команду с префиксом `SSLKEYLOGFILE="$PWD/.pki/session.keys"` и затем укажи этот файл в **Preferences → Protocols → TLS → (Pre)-Master-Secret log filename**. Журнал нужен именно от сеанса из открытого захвата. Он позволяет расшифровать этот трафик, поэтому хранится локально. [Расшифровка TLS в Wireshark](https://wiki.wireshark.org/TLS).

tls_keylog=$(mktemp /tmp/diploma-tls.XXXXXXXX)

printf 'GET / HTTP/1.1\r\nHost: localhost:8443\r\nConnection: close\r\n\r\n' |
  openssl s_client -connect 127.0.0.1:8443 -servername localhost \
    -CAfile .pki/root.crt -verify_hostname localhost -verify_return_error \
    -tls1_3 -keylogfile "$tls_keylog" -brief -ign_eof

printf '\nФайл для Wireshark: %s\n' "$tls_keylog"

## 5. Проверить доверие в Firefox
Создай отдельный профиль и открой тестовый сайт. При первом открытии ожидается предупреждение о неизвестном издателе.

```bash
mkdir -p .firefox-lab
firefox --no-remote --profile "$(pwd)/.firefox-lab" https://localhost:8443/
```

В этом окне открой `about:preferences#privacy`. В разделе сертификатов выбери **Просмотр сертификатов → Центры сертификации → Импортировать**, укажи `.pki/root.crt` и разреши доверять этому CA для идентификации веб-сайтов. Перезагрузи `https://localhost:8443/`. Сведения о соединении открываются значком слева от адреса. Проверь, что Firefox показывает защищённое соединение и издателя `HTTPS Lab Root`. Импорт относится к учебному профилю. [Доверенные CA в Firefox](https://support.mozilla.org/en-US/kb/setting-certificate-authorities-firefox).

## 6. Сравнить RSA и EC

При создании CSR можно поменять размер RSA-ключа или выбрать эллиптическую кривую. Параметры CA и серверные расширения оставь теми же, чтобы сравнивать варианты при одинаковых условиях.

```bash
umask 077

for bits in 2048 3072; do
  openssl req -new -newkey "rsa:$bits" -noenc -subj '/CN=localhost' \
    -keyout ".pki/rsa-$bits.key" -out ".pki/rsa-$bits.csr"
done

for curve in P-256 P-384; do
  openssl req -new -newkey ec -pkeyopt "ec_paramgen_curve:$curve" -noenc \
    -subj '/CN=localhost' -keyout ".pki/ec-$curve.key" -out ".pki/ec-$curve.csr"
done

for name in rsa-2048 rsa-3072 ec-P-256 ec-P-384; do
  openssl x509 -req -in ".pki/$name.csr" -CA .pki/root.crt -CAkey .pki/root.key \
    -CAcreateserial -sha256 -days 30 -extfile .pki/server.ext -out ".pki/$name.crt"
done

for name in rsa-2048 rsa-3072 server ec-P-256 ec-P-384; do
  openssl verify -x509_strict -CAfile .pki/root.crt -purpose sslserver \
    -verify_hostname localhost ".pki/$name.crt"
  openssl x509 -in ".pki/$name.crt" -outform DER | wc -c
done
```

Для сетевой проверки подставь соответствующую пару файлов в команду Uvicorn и заново выполни HTTPS-запрос. В выводе `openssl x509 -noout -text -in <сертификат>` поле `Public Key Algorithm` описывает ключ сайта, а `Signature Algorithm` — подпись CA. Например, сертификат с ключом EC в этом опыте тоже подписан корневым ключом RSA. Размер DER показывает объём сертификата в двоичном представлении.

## Что смотреть при сбое

| Симптом | Что проверить |
| --- | --- |
| `Connection refused` | Запущен ли нужный экземпляр Uvicorn и совпадает ли порт. |
| `Address already in use` | Какая программа слушает порт. На Linux это видно в `ss -ltnp`. |
| `unable to get local issuer certificate` | Передан ли curl нужный `root.crt` и импортирован ли он в тот профиль Firefox, где открыт сайт. |
| Ошибка имени | Проверь URL и расширение SAN командой `openssl x509 -in .pki/server.crt -noout -ext subjectAltName`. |
| TLS-подключение не удаётся | `openssl s_client` показывает согласованную версию, шифр и результат проверки. |

```bash
openssl s_client -connect 127.0.0.1:8443 -servername localhost \
  -CAfile .pki/root.crt -verify_hostname localhost -verify_return_error \
  -tls1_3 -brief </dev/null
```
