
# Первичное сканирование `nmap`

Скан:
```bash
nmap -p- --min-rate 10000 10.10.11.80 -oN nmap.initial -T5
```

Вывод:
``` 
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-21 03:58 EST
Warning: 10.10.11.80 giving up on port because retransmission cap hit (2).
Nmap scan report for 10.10.11.80
Host is up (0.32s latency).
Not shown: 36329 filtered tcp ports (no-response), 29203 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
8080/tcp open  http-proxy

Nmap done: 1 IP address (1 host up) scanned in 19.45 seconds
```

Скан конкретных служб:
``` bash
# Detailed service enumeration
nmap -sC -sV -p 22,80,8080 -oN nmap.initial 10.10.11.80 -T5
```

Вывод:
```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 3e:ea:45:4b:c5:d1:6d:6f:e2:d4:d1:3b:0a:3d:a9:4f (ECDSA)
|_  256 64:cc:75:de:4a:e6:a5:b4:73:eb:3f:1b:cf:b4:e3:94 (ED25519)
80/tcp   open  http    nginx 1.18.0 (Ubuntu)
|_http-title: Did not follow redirect to http://editor.htb/
|_http-server-header: nginx/1.18.0 (Ubuntu)
8080/tcp open  http    Jetty 10.0.20
|_http-open-proxy: Proxy might be redirecting requests
| http-methods: 
|_  Potentially risky methods: PROPFIND LOCK UNLOCK
| http-cookie-flags: 
|   /: 
|     JSESSIONID: 
|_      httponly flag not set
|_http-server-header: Jetty(10.0.20)
| http-webdav-scan: 
|   WebDAV type: Unknown
|   Server Type: Jetty(10.0.20)
|_  Allowed Methods: OPTIONS, GET, HEAD, PROPFIND, LOCK, UNLOCK
| http-robots.txt: 50 disallowed entries (15 shown)
| /xwiki/bin/viewattachrev/ /xwiki/bin/viewrev/ 
| /xwiki/bin/pdf/ /xwiki/bin/edit/ /xwiki/bin/create/ 
| /xwiki/bin/inline/ /xwiki/bin/preview/ /xwiki/bin/save/ 
| /xwiki/bin/saveandcontinue/ /xwiki/bin/rollback/ /xwiki/bin/deleteversions/ 
| /xwiki/bin/cancel/ /xwiki/bin/delete/ /xwiki/bin/deletespace/ 
|_/xwiki/bin/undelete/
| http-title: XWiki - Main - Intro
|_Requested resource was http://10.10.11.80:8080/xwiki/bin/view/Main/
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 10.22 seconds
```

---
# Анализ web сервера

Добавляем домен в `/etc/hosts`:

![[Pasted image 20251121120329.png]]

По пути `http://editor.htb:8080/xwiki/bin/view/Main/` открывается `Wiki` страница:

![[Pasted image 20251121120559.png]]

По пути `http://editor.htb:80` основная страница сайта:

![[Pasted image 20251121120649.png]]

В `xWiki` видим версию `15.10.8`:

![[Pasted image 20251121123502.png]]

---

# Эксплуатация уязвимости

Существует эксплойт на RCE уязвимость `CVE-2025-24893`: `https://github.com/dollarboysushil/CVE-2025-24893-XWiki-Unauthenticated-RCE-Exploit-POC`.

![[Pasted image 20251121124047.png]]

---

# Получения юзера

Пробуем искать файлы со строкой "password" и названием в пути "wiki":

```bash
find / -type d -iname "*xwiki*" -exec grep -rni password {} \; 2>/dev/null
```

![[Pasted image 20251121132124.png]]

В выводе видим пароль: `theEd1t0rTeam99`.

В системе известен только 1 пользователь: 
```bash
$ ls /home
oliver
```

Попытка подключиться по SSH:

```
ssh oliver@10.10.11.80

theEd1t0rTeam99
```

![[Pasted image 20251121132336.png]]

Пароль подошёл. Получаем пользовательский флаг:

``` 
b32e84619b9d36ced879fba9487c90aa
```

---

# Получение `root`

Ищем файлы со специальным разрешениями:

``` bash
find / -user root -perm /4000 2> /dev/null
```

![[Pasted image 20251121133141.png]]

Из всех них для повышения привилегий подходит только этот:

```
/opt/netdata/usr/libexec/netdata/plugins.d/ndsudo
```

Находим `PoC`:

![[Pasted image 20251121133407.png]]

Компилируем и передаём на сервер эксплойт:

![[Pasted image 20251121133939.png]]

Выполняем эксплойт по инструкции с `github`:

![[Pasted image 20251121134524.png]]

Получаем `root` флаг:

``` 
e363357c3d0785365ac088f8096a041b
```

