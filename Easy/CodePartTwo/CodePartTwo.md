# Первичный скан `nmap`

```bash
# check is host up
nmap --min-rate 10000 -n -Pn -A -sC -sV -v 10.10.11.82 -T5

# Initial port scan
nmap -p- --min-rate 10000 10.10.11.82 -oN nmap.initial -T5
```

```bash
# Detailed service enumeration
nmap -sC -sV -p 22,80 -oA nmap.sV 10.10.11.82
```

Вывод:
```
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-17 02:27 EST
Warning: 10.10.11.82 giving up on port because retransmission cap hit (2).
Nmap scan report for 10.10.11.82
Host is up (0.093s latency).
Not shown: 57153 closed tcp ports (reset), 8380 filtered tcp ports (no-response)
PORT     STATE SERVICE
22/tcp   open  ssh
8000/tcp open  http-alt

Nmap done: 1 IP address (1 host up) scanned in 14.97 seconds
```

---

# 10.10.11.82:8000

По адресу `http://10.10.11.82:8000` доступно Web-приложение:

![[Pasted image 20251117104549.png]]
Здесь через кнопку `DOWNLOAD APP` можно скачать приложение zip файлом - `app.zip`. Структура файлы:

![[Pasted image 20251117104652.png]]

---

# js2py\==0.74

В `requirements.txt` можно заметить уязвимую на RCE библиотеку `js2py`. Она используется в коде `app.py` для исполнения js кода, написанного пользователем:

![[Pasted image 20251117104841.png]]

Находим CVE:

![[Pasted image 20251117105154.png]]

---

# Эксплуатация

На notcve.org получаем payload: [GitHub - naclapor/CVE-2024-28397: This repository contains a python exploit code for CVE-2024-28397 intended for use on the "CodePartTwo" machine on Hack The Box (HTB).](https://github.com/naclapor/CVE-2024-28397)

и запускаем его:

![[Pasted image 20251117120848.png]]

Сделаем нормальный терминал:

```python
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

---

# Анализ сервера

Существует файл базы данных, содержащий хэши паролей пользователей:

![[Pasted image 20251117122925.png]]

Раскодируем пароли пользователей с помощью CrackStation:

![[Pasted image 20251117123037.png]]

![[Pasted image 20251117123200.png]]

``` 
fede1 password
marco sweetangelbabylove
samm 123456
```

Переключаемся на `marco`:
```
su marco
```

Получаем флаг в директории пользователя `/home/marco`:

![[Pasted image 20251117123702.png]]

```
ceeddfa018ddb8def3b1555e5ca0ff40
```

---

# Повышение привилегий

Через `sudo -l` узнаём о доступных от `sudo` исполняемых файлах:

![[Pasted image 20251117124727.png]]

В директории `/home/marco` изучаем существующие файл. Останавливаемся на `npbackup.conf`. Замечаем параметры, которые потенциально могут где-то исполняться:

![[Pasted image 20251117125108.png]]

`marco` не имеет прав на редактирование этого файла, но он может создать такой же, который уже будет отредактирован:

Заполняем эти параметры `chmod u+s /bin/bash`:

![[Pasted image 20251117125517.png]]

Запускаем доступный `marco` скрипт:

![[Pasted image 20251117125741.png]]

Теперь `/bin/bash` может исполняться любым пользователем:

![[Pasted image 20251117125918.png]]

```bash
bash -p
```

Получаем флаг в директории `/root/`:

![[Pasted image 20251117130008.png]]

``` 
ea8daa972f02795677bb1c4b2beec709
```