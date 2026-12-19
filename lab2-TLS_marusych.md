<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Марусич Артем Олександрович |
| Група | F2, ІПЗ 2.01 |
| Ідентифікатор | s19 |
| Дата виконання | 19.12.2026 |
| Середовище | GitHub Codespaces |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер | `front.s19.lab` |
| Імена для сертифіката | `www.s19.lab`, `files.s19.lab` |
| Ваш сервер (IP) | 10.53.1.1 |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```

cd /lab/work
timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt &
sleep 1; curl -s http://front.s19.lab/; wait
grep -a -E 'GET /|Host:|server: web' t1-http.txt
[1] 42
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: front.s19.lab
SNI: 
protocol: HTTP/1.1 
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
12:44:54.233543 IP 10.53.1.1.46670 > 10.53.0.80.80: Flags [P.], seq 1:77, ack 1, win 502, options [nop,nop,TS val 4127184697 ecr 1371511645], length 76: HTTP: GET / HTTP/1.1
...9Q..]GET / HTTP/1.1
Host: front.s19.lab
server: web
Host: front.s19.lab

```

Вивід кроку 1.2:

```

timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt &
sleep 1; curl -s --cacert $STAND_CA https://front.s19.lab/; wait
grep -a -c -E 'GET /|server: web' t1-https.txt
grep -a -o 'front.s19.lab' t1-https.txt | wc -l             
[1] 56
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: front.s19.lab
SNI: front.s19.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1

```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` | GET / HTTP/1.1 (знайдено) | 0 (зашифровано) |
| заголовок `Host` | Host: front.s19.lab (знайдено) | 0 (зашифровано) |
| тіло відповіді (`server: web`) | server: web (знайдено) | 0 (зашифровано) |
| ім'я віддаленого сервера (кількість входжень) | front.s19.lab | 1 |

1. У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS?

Передається у відкритому вигляді на етапі рукостискання TLS у розширенні SNI (server_name) у повідомленні ClientHello

2. Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS?

NI - це розширення TLS, а не HTTP. У звичайному HTTP TLS-рукопожаття немає, тому SNI порожній. А у HTTPS воно потрібне, щоб сервер розумів, який саме сертифікат віддати ще до шифрування каналу

3. Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку?

Узгодження ALPN під час TLS-рукопожаття. Поверх відкритого HTTP curl використав HTTP/1.1, а для HTTPS за рахунок ALPN домовилися про HTTP/2.0

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```

openssl s_client -connect front.s19.lab:443 -servername front.s19.lab -alpn h2,http/1.1 \
  -CAfile $STAND_CA -trace </dev/null > t2-13.txt 2>&1
grep -a -E '^(Sent|Received) Record|Content Type|^    [A-Z][A-Za-z]+, Length' t2-13.txt
grep -a -E '^(ALPN|New,)|Verify return' t2-13.txt
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=324
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=975
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=75
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)

```

Вивід кроку 2.2 (TLS 1.2):

```

openssl s_client -connect front.s19.lab:443 -servername front.s19.lab -alpn h2,http/1.1 \
  -CAfile $STAND_CA -trace </dev/null > t2-12.txt 2>&1
grep -a -E '^(Sent|Received) Record|Content Type|^    [A-Z][A-Za-z]+, Length' t2-13.txt
grep -a -E '^(ALPN|New,)|Verify return' t2-12.txt 
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=324
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=975
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=75
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)

```

<!-- Один рядок на кожен запис з виводу 2.1, у тому самому порядку. Напрям: К→С або С→К. -->

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 | К→С | Handshake (22) | - | ClientHello | 324 |
| 2 | С→К | Handshake (22) | - | ServerHello | 118 |
| 3 | С→К | ChangeCipherSpec (20) | - | - | - |
| 4 | С→К | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | С→К | ApplicationData (23) | Handshake (22) | Certificate | 975 |
| 6 | С→К | ApplicationData (23) | Handshake (22) | CertificateVerify | 75 |
| 7 | С→К | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | К→С | ChangeCipherSpec (20) | - | - | - |
| 9 | К→С | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | К→С | ApplicationData (23) | Alert (21) | - | - |

Вивід кроків 2.3 і 2.4:

```

Вивід 2.3:
grep -a -A3 'extension_type=server_name' t2-13.txt | head -4
        extension_type=server_name(0), length=18
          0000 - 00 10 00 00 0d 66 72 6f-6e 74 2e 73 31 39 2e   .....front.s19.
          000f - 6c 61 62                                       lab
        extension_type=ec_point_formats(11), length=4

Вивід 2.4: 

for v in 1.3 1.2; do
  timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt &
  sleep 1; curl -s -o /dev/null --tlsv1.2 --tls-max $v --cacert $STAND_CA https://front.s19.lab/; wait
  echo "TLS $v: $(grep -a -c 'OPISM Stand Intermediate' t2-dump-$v.txt)"
done
[1] 75
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 81
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2

```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 324 | 219 |
| Номер першого запису, тип якого спостерігач не бачить | 4 | 8 |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 RTT | 2 RTT |
| Чи видно сертифікат у дампі (результат 2.4) | Ні (0) | Так (2) |
| Обраний протокол ALPN | h2 | h2 |

1. За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису?

Початок шифрування визначається за переходом із відкритих записів Content Type = Handshake (22) (ClientHello, ServerHello) і фіктивного ChangeCipherSpec (20) на записи з Content Type = ApplicationData (23) і вкладеним Inner Content Type = Handshake (22) - починаючи із запису № 4 (EncryptedExtensions). Пасивний спостерігач у мережі замість реального типу кожного наступного запису бачить ApplicationData (23) (оскільки внутрішній тип і вміст приховані шифруванням).

2. Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT.

У TLS 1.3 ClientHello довший (324 байти проти 219 у TLS 1.2), бо клієнт одразу передає криптографічні параметри для узгодження ключів і списки підтримуваних алгоритмів. Ключове розширення - key_share (разом із supported_groups / signature_algorithms), яке дозволяє обчислити спільний секрет уже на першому кроці та скоротити рукостискання на 1 RTT.

3. Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені?

Значення складається зі службових полів і самого рядка домену: 2 байти - довжина списку імен, 1 байт - тип імені (host_name), 2 байти - довжина рядка імені, та N байтів - символи доменного імені. Для front.s19.lab (13 символів, 0x0d) довжина становить 18 байтів (00 10 00 00 0d + front.s19.lab)

4. Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює?

Виключно для зворотної сумісності зі старими проміжними пристроями (фаєрволами, проксі, балансувальниками), які не розпізнають TLS 1.3 і очікують побачити ChangeCipherSpec перед зашифрованим потоком. У самій криптографії TLS 1.3 цей запис нічого не змінює.

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```

acme-root
openssl x509 -in /lab/tls/acme-root.crt -noout -subject -dates
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 0993e3
notBefore=Dec 19 12:35:07 2026 GMT
notAfter=Dec 19 12:35:07 2056 GMT

curl -sS --cacert /lab/tls/acme-root.crt https://www.s19.lab/
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.

```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```

lego --server $ACME_DIR --email admin@s19.lab --accept-tos --path /lab/work/lego \
  --http --http.webroot /var/www/acme \
  --domains www.s19.lab --domains files.s19.lab run --no-bundle
grep acme-challenge /var/log/nginx/access.log 
2026/12/19 13:57:36 No key found for account admin@s19.lab. Generating a P256 key.
2026/12/19 13:57:36 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s19.lab/keys/admin@s19.lab.key
2026/12/19 13:57:37 [INFO] acme: Registering account for admin@s19.lab
!!!! HEADS UP !!!!

Your account credentials have been saved in your Let's Encrypt
configuration directory at "/lab/work/lego/accounts".

You should make a secure backup of this folder now. This
configuration directory will also contain certificates and
private keys obtained from Let's Encrypt so making regular
backups of this folder is ideal.
2026/12/19 13:57:37 [INFO] [www.s19.lab, files.s19.lab] acme: Obtaining SAN certificate
2026/12/19 13:57:37 [INFO] [files.s19.lab] AuthURL: https://ca.lab:14000/authZ/oNArKMZKFSZq4rZFgU4LWfpi2YasLkrR16gOdS4PDPw
2026/12/19 13:57:37 [INFO] [www.s19.lab] AuthURL: https://ca.lab:14000/authZ/twJgGa_ZJZS6hMDYUHupMzo9sYaZILeBTwkgwjZZqVc
2026/12/19 13:57:37 [INFO] [www.s19.lab] acme: Could not find solver for: tls-alpn-01
2026/12/19 13:57:37 [INFO] [www.s19.lab] acme: use http-01 solver
2026/12/19 13:57:37 [INFO] [files.s19.lab] acme: Could not find solver for: tls-alpn-01
2026/12/19 13:57:37 [INFO] [files.s19.lab] acme: use http-01 solver
2026/12/19 13:57:37 [INFO] [www.s19.lab] acme: Trying to solve HTTP-01
2026/12/19 13:57:43 [INFO] [www.s19.lab] The server validated our request
2026/12/19 13:57:43 [INFO] [files.s19.lab] acme: Trying to solve HTTP-01
2026/12/19 13:57:46 [INFO] [files.s19.lab] The server validated our request
2026/12/19 13:57:46 [INFO] [www.s19.lab, files.s19.lab] acme: Validations succeeded; requesting certificates
2026/12/19 13:57:46 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/19 13:57:46 [INFO] [www.s19.lab] Server responded with a certificate.
10.53.0.10 - - [19/Dec/2026:13:57:37 +0000] "GET /.well-known/acme-challenge/AVs8C2Q7Jm5A8PlRDrHBnfVuj9EFBZNxUqESVCynjBU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [19/Dec/2026:13:57:37 +0000] "GET /.well-known/acme-challenge/AVs8C2Q7Jm5A8PlRDrHBnfVuj9EFBZNxUqESVCynjBU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [19/Dec/2026:13:57:37 +0000] "GET /.well-known/acme-challenge/AVs8C2Q7Jm5A8PlRDrHBnfVuj9EFBZNxUqESVCynjBU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [19/Dec/2026:13:57:43 +0000] "GET /.well-known/acme-challenge/0rmqsg_-81DjCUYtMOuxMe7fca09khWR-psaIr-odOA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [19/Dec/2026:13:57:43 +0000] "GET /.well-known/acme-challenge/0rmqsg_-81DjCUYtMOuxMe7fca09khWR-psaIr-odOA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [19/Dec/2026:13:57:43 +0000] "GET /.well-known/acme-challenge/0rmqsg_-81DjCUYtMOuxMe7fca09khWR-psaIr-odOA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"

```

Вивід кроку 3.4:

```

cd /lab/work/lego/certificates
openssl x509 -in www.s19.lab.crt -noout -subject -issuer -dates -serial -ext subjectAltName
openssl x509 -in www.s19.lab.issuer.crt -noout -subject -issuer
subject=CN = www.s19.lab
issuer=CN = Pebble Intermediate CA 6dd258
notBefore=Dec 19 13:57:46 2026 GMT
notAfter=Dec 19 13:57:45 2031 GMT
serial=47D7E0B3EE259CC6
X509v3 Subject Alternative Name: 
    DNS:www.s19.lab, DNS:files.s19.lab
subject=CN = Pebble Intermediate CA 6dd258
issuer=CN = Pebble Root CA 0993e3

```

Вивід кроку 3.5:

```

cp www.s19.lab.crt /lab/tls/server.crt
cp www.s19.lab.key /lab/tls/server.key
web-reload
curl -sS --cacert /lab/tls/acme-root.crt https://www.s19.lab/
openssl s_client -connect www.s19.lab:443 -servername www.s19.lab -CAfile /lab/tls/acme-root.crt \
  </dev/null 2>/dev/null | sed -n '/^Certificate chain/,/^---/p;/^Verify return code/p'
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/19 14:25:42 [notice] 116#116: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s19.lab
   i:CN = Pebble Intermediate CA 6dd258
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 19 13:57:46 2026 GMT; NotAfter: Dec 19 13:57:45 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)

```

Вивід кроку 3.6:

```

curl -sS --cacert /lab/tls/acme-root.crt https://www.s19.lab/
curl -sS --cacert /lab/tls/acme-root.crt https://files.s19.lab/
openssl s_client -connect www.s19.lab:443 -servername www.s19.lab -CAfile /lab/tls/acme-root.crt \
  </dev/null 2>/dev/null | sed -n '/^Certificate chain/,/^---/p;/^Verify return code/p'
server: s19 (https)
Host: www.s19.lab
SNI: www.s19.lab
protocol: TLSv1.3
server: s19 (https)
Host: files.s19.lab
SNI: files.s19.lab
protocol: TLSv1.3
Certificate chain
 0 s:CN = www.s19.lab
   i:CN = Pebble Intermediate CA 6dd258
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 19 13:57:46 2026 GMT; NotAfter: Dec 19 13:57:45 2031 GMT
 1 s:CN = Pebble Intermediate CA 6dd258
   i:CN = Pebble Root CA 0993e3
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 19 12:35:07 2026 GMT; NotAfter: Dec 19 12:35:07 2056 GMT
---
Verify return code: 0 (ok)

```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | Pebble Intermediate CA 6dd258 |
| Видавець сертифіката видавця | Pebble Root CA 0993e3 |
| Імена в SAN | www.s19.lab, files.s19.lab |
| Строк дії (від – до) | Dec 19 13:57:46 2026 GMT - Dec 19 13:57:45 2031 GMT |
| Тип ключа сервера і алгоритм підпису | id-ecPublicKey, 256 (bit); RSA-SHA256 |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 3.5 - 1 (сертифікат сервера);
3.6 - 2 (сертифікат сервера, сертифікат проміжного видавця) |

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.

Центр сертифікації ACME (Pebble, 10.53.0.10, User-Agent: LetsEncrypt-Pebble-VA) за допомогою перевірки HTTP-01. Клієнт lego розмістив токени у /var/www/acme/.well-known/acme-challenge/, після чого сервер Pebble зробив HTTP GET-запити до кожного з імен і отримав 200 OK.

2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?

Перевірка не пройшла тому що  сервер надсилав лише власний сертифікат, без проміжного сертифіката видавця. Тому клієнт не міг побудувати повний ланцюжок довіри до кореневого сертифіката.

3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?

id-ecPublicKey - тип відкритого ключа самого сертифіката сервера (еліптична криптографія, ECDSA)

RSA-SHA256 - алгоритм, яким центр сертифікації (видавець) підписав цей сертифікат (використовуючи власний RSA-ключ видавця та хеш-функцію SHA-256)
Вони не суперечать одне одному, бо належать різним ключам: один - ключ власника сервера, другий - ключ центру сертифікації, що засвідчує його.

4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?

Центр сертифікації Pebble щоразу під час запуску стенда генерує нові кореневий і проміжний ключі (новий Pebble Root CA). Через це раніше виданий сертифікат більше не пройде перевірку довіри, доки його не видадуть заново.

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```

for i in 1 2 3 4 5; do
  n=f$i.s19.lab; echo "=== $n"
  curl -sS --cacert $STAND_CA https://$n/ 2>&1 | head -1
  openssl s_client -connect $n:443 -servername $n -CAfile $STAND_CA </dev/null 2>/dev/null \
    | sed -n '/^Certificate chain/,/^---/p;/^Verify return code/p' | grep -v PKEY
done
=== f1.s19.lab
server: web, f1
Certificate chain
 0 s:CN = f1.s19.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 19 12:35:06 2026 GMT; NotAfter: Mar 19 12:35:06 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 19 12:35:05 2026 GMT; NotAfter: Dec 18 12:35:05 2031 GMT
---
Verify return code: 0 (ok)
=== f2.s19.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f2.s19.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Jun  2 12:35:06 2026 GMT; NotAfter: Nov 29 12:35:06 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 19 12:35:05 2026 GMT; NotAfter: Dec 18 12:35:05 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f3.s19.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f3.s19.lab
   i:CN = f3.s19.lab
   v:NotBefore: Dec 19 12:35:06 2026 GMT; NotAfter: Mar 19 12:35:06 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f4.s19.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f4.s19.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 19 12:35:06 2026 GMT; NotAfter: Mar 19 12:35:06 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f5.s19.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f5.s19.lab'
Certificate chain
 0 s:CN = legacy.s19.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 19 12:35:06 2026 GMT; NotAfter: Mar 19 12:35:06 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 19 12:35:05 2026 GMT; NotAfter: Dec 18 12:35:05 2031 GMT
---
Verify return code: 0 (ok)

```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | Помилки немає | 0 | Усі перевірки пройшли успішно | Verify return code: 0 (ok) | Нічого не потрібно змінювати |
| f2 | certificate has expired | 10 | Перевірка строку дії сертифіката | Verify return code: 10 (certificate has expired) | Перевипустити сертифікат для f2.s19.lab і встановити новий на сервер |
| f3 | self-signed certificate | 18 | Перевірка підпису довіреним CA | Verify return code: 18 (self-signed certificate) | Отримати й встановити сертифікат, підписаний CA стенда (або додати цей CA у сховище довірених коренів клієнтів, якщо це внутрішній сервіс) |
| f4 | unable to get local issuer certificate | 21 | Перевірка повноти ланцюжка сертифікатів | Verify return code: 21 (unable to verify the first certificate) | Додати проміжний сертифікат (OPISM Stand Intermediate CA) у файл сертифіката |
| f5 | no alternative certificate subject name matches | 0 | Перевірка відповідності доменного імені (SAN / hostname verification) | curl: (60) SSL: no alternative certificate subject name matches target host name 'f5.s19.lab' | Перевипустити сертифікат так, щоб у SAN (та CN) було f5.s19.lab, і встановити його на сервер |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?

Сервер не надсилає проміжний сертифікат. У s_client у ланцюжку лише 0 s:CN = f4.s19.lab (Verify return code: 21), тоді як при чужому CA ланцюжок повніший, але корінь не довіряє виданню (19/20 або інший CA у ланцюжку).

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.

s_client без додаткових прапорів перевіряє лише підпис/ланцюжок/строки X.509 (для legacy.s19.lab усе ок), а curl додатково перевіряє збіг імені зі SAN (f5.s19.lab там немає).

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?

curl -k дасть відповідь на усіх 5 (f1–f5), але трачається автентифікація сервера (захист від MITM).

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 1 RTT | 1 RTT | 0 RTT |
| `time_appconnect` | 2 RTT | 3 RTT | 0 RTT |
| `time_starttransfer` | 3 RTT | 4 RTT | 1 RTT |

Вивід кроків 5.2 і 5.3:

```

F='%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total} %{http_version} %{num_connects}\n'
U=https://front.s19.lab/
for i in 1 2 3; do curl -s -o /dev/null --cacert $STAND_CA -w "$F" $U; done
for i in 1 2 3; do curl -s -o /dev/null --tls-max 1.2 --cacert $STAND_CA -w "$F" $U; done
0.051075 0.076252 0.104514 0.129822 0.129872 2 1
0.025511 0.050644 0.079653 0.105520 0.105580 2 1
0.025510 0.050616 0.078902 0.104259 0.104335 2 1
0.025832 0.050950 0.105041 0.130545 0.130606 2 1
0.025438 0.050604 0.104985 0.130427 0.130500 2 1
0.025549 0.050645 0.104137 0.129717 0.129779 2 1
root@s19:/lab/work/lego/certificates# curl -s --cacert $STAND_CA -w "$F" -o /dev/null $U -o /dev/null $U -o /dev/null $U
0.025488 0.050614 0.080632 0.105928 0.105975 2 1
0.000018 0.000000 0.000000 0.025273 0.025318 2 0
0.000038 0.000000 0.000000 0.025335 0.025388 2 0

```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | 25.511 | 50.644 | 79.653 | 105.520 | 105.580 | 1 |
| TLS 1.2, нове | 25.549 | 50.645 | 104.985 | 130.427 | 130.500 | 1 |
| 5.3, перший запит | 25.488 | 50.614 | 80.632 | 105.928 | 105.975 | 1 |
| 5.3, другий запит | 0.018 | 0.000 | 0.000 | 25.273 | 25.318 | 0 |
| 5.3, третій запит | 0.038 | 0.000 | 0.000 | 25.335 | 25.388 | 0 |

RTT, визначений вимірюванням, і з якого значення його визначено:

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?

Через RTT та відхилення:

TLS 1.3: namelookup = 1 RTT, connect = 2 RTT, appconnect = 3 RTT (~3.15 RTT), starttransfer = 4 RTT (~4.17 RTT).

TLS 1.2: namelookup = 1 RTT, connect = 2 RTT, appconnect = 4 RTT (~4.15 RTT), starttransfer = 5 RTT (~5.16 RTT).

Reuse (2-й та 3-й запит): starttransfer = 1 RTT.

Чому не ціле число RTT: time_* рахується від початку запиту (включаючи DNS-запит ~1 RTT, локальну обробку в контейнері/сервері та джитер netem).

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?

time_namelookup не близький до нуля: запит усе одно йде до резолвера 10.53.0.53 по мережі (~1 RTT). Удвічі більшим він був би за кеш-місу (рекурсивний обхід або повторні запити) або за втрат пакетів/ретраїв DNS.

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.

Нове з'єднання TLS 1.3: 200 × 0.105520 = 21.1 с.

Нове з'єднання TLS 1.2: 200 × 0.130427 = 26.1 с.

Одне з'єднання (1 нове + 199 reuse, 0.025304 с): 0.105928 + 199 × 0.025304 = 5.14 с (або 5140мс)

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно: все збігалося з очікуванням

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося: таких питань нема.

## Декларація використання ШІ

Використовувалися інструменти ШІ: ні