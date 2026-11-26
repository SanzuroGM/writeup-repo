# 🛡️ CTF Writeups & Lab Reports

Репозиторий с моими отчётами (writeups) по решению задач и лабораторий на платформах **HackTheBox** и **TryHackMe**.

Здесь я документирую процесс прохождения машин, разбираю уязвимости, описываю методологию и фиксирую извлечённые уроки. Цель — закрепить практические навыки и показать прозрачный прогресс в области кибербезопасности.

---

## 📁 Структура репозитория

```
.
├── hackthebox/
│   ├── linux/
│   │   ├── easy/
│   │   │   └── machine-name/
│   │   │       ├── README.md        # полный writeup
│   │   │       ├── screenshots/     # скриншоты ключевых шагов
│   │   │       └── scripts/         # эксплойты/автоматизация
│   │   ├── medium/
│   │   └── hard/
│   ├── windows/
│   │   ├── easy/
│   │   ├── medium/
│   │   └── hard/
│   └── challenges/                  # отдельные CTF-задачи (web, crypto, pwn и т.д.)
│
├── tryhackme/
│   ├── rooms/
│   │   ├── beginner/                # начальные румы
│   │   ├── intermediate/
│   │   └── advanced/
│   └── paths/                       # отчёты по завершённым learning paths
│
├── templates/
│   └── writeup-template.md          # шаблон для новых отчётов
│
└── README.md
```

---

## 📝 Формат отчётов

Каждый writeup следует единой структуре (см. [`templates/writeup-template.md`](templates/writeup-template.md)):

- **Метаданные**: платформа, название, сложность, ОС, дата, теги
- **Разведка** (Recon): сканирование, enumeration
- **Эксплуатация** (Foothold): найденные уязвимости и шаги атаки
- **Повышение привилегий** (Privilege Escalation)
- **Флаги**: user / root (с указанием, что это учебная среда)
- **Выводы**: чему научился, какие инструменты освоил

---

## 🧰 Используемый инструментарий

| Категория | Инструменты |
|-----------|-------------|
| Разведка | `nmap`, `gobuster`, `ffuf`, `enum4linux`, `rustscan` |
| Веб | `Burp Suite`, `curl`, `sqlmap`, `nikto` |
| Эксплуатация | `metasploit`, `msfvenom`, `searchsploit` |
| Повышение привилегий | `linpeas`, `winpeas`, `sudo -l`, `GTFOBins`, `PowerUp` |
| Пароли | `hydra`, `john`, `hashcat` |
| Пост-эксплуатация | `netcat`, `chisel`, `ssh`, `impacket` |
| Прочее | `Wireshark`, `CyberChef`, `python3` |

---

## 🎯 Прогресс

### HackTheBox
| Машина | ОС | Сложность | Статус | Ссылка |
|--------|----|-----------|--------|--------|
| — | — | — | — | — |

> Обновляю таблицу по мере прохождения новых машин.

### TryHackMe
| Room / Path | Категория | Статус | Ссылка |
|-------------|-----------|--------|--------|
| — | — | — | — |

---

## ⚠️ Дисклеймер

Все отчёты опубликованы **исключительно в образовательных целях**. Машины HackTheBox и комнаты TryHackMe — это легальные учебные среды, специально предназначенные для отработки навыков. Описанные техники **не должны** применяться к системам без явного письменного разрешения владельца. Автор не несёт ответственности за любое неэтичное или незаконное использование материалов.

---

## 🔗 Полезные ссылки

- [HackTheBox](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [GTFOBins](https://gtfobins.github.io/)
- [HackTricks](https://book.hacktricks.xyz/)

---

## 📬 Контакты

- GitHub: [@your-username](https://github.com/your-username)
- Telegram: `@your_handle`

---

> ⭐ Если материалы оказались полезны — поставьте звезду репозиторию.
