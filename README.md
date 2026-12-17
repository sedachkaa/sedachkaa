<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=1200&color=F7A63DFF&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+KSD+%F0%9F%91%8B;C%2B%2B+%26+Python+Developer;Windows+tools+%C2%B7+networking+%C2%B7+games;Making+LAN+parties+work+without+Hamachi" alt="Hi, I'm KSD — C++ & Python developer" />

<br>

Пишу небольшие вещи под Windows: сеть, туннели, обёртки над чужими утилитами.<br>
Почти всё начинается с вопроса «а почему это нельзя сделать в один клик?»

</div>

<br>

---

### Что у меня есть

|  | Проект | О чём это |
| :--: | :-- | :-- |
| 🛰️ | **[sidelane](https://github.com/sedachkaa/sidelane)** | Лобби и проброс портов через сеть Steam. Для игры с друзьями без Hamachi |
| 🧩 | **[zapret-manager](https://github.com/sedachkaa/zapret-manager)** | Окно для zapret и tg-ws-proxy: статус, обновления, hosts-фиксы |
| 🌐 | **[sites](https://github.com/sedachkaa/sites)** | HTML-страницы, которые я собирал по ходу |

---

## 🛰️ Sidelane

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Steamworks-1b2838?style=flat-square&logo=steam&logoColor=white" alt="Steamworks"> <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows">

Самая большая моя штука. Хост поднимает лобби, выбирает порт своего сервера — Minecraft, Terraria, Factorio, что угодно — и раздаёт его друзьям через сеть Steam. Друг нажимает «Подключиться», игра открывает `127.0.0.1:25565` и думает, что сервер стоит в соседней комнате. Ни белого IP, ни настройки роутера, ни установки Hamachi.

Что внутри:

- работает на официальном Steamworks API — `ISteamNetworkingSockets`, P2P и relay от Valve, клиент Steam никто не патчит;
- лобби на 8 человек: код входа, пароль (на хосте лежит только его SHA-256), чат, список участников с аватарами и пингом, кик и бан;
- портов можно раздать сразу несколько, а если у друга нужный порт занят своей игрой — Sidelane сам подберёт свободный и покажет его;
- серверы игр находятся сами: смотрю, что реально слушает на машине, и подставляю название игры;
- сворачивается в трей, умеет работать из консоли (`python main.py host --port 25565`), а установщик сам добавляет ярлык в библиотеку Steam.

Писал в первую очередь под себя и друзей. Отсюда и AppID `480` (тестовый Spacewar) — для публикации в Steam нужен свой.

<sub>Python · ctypes · tkinter · PyInstaller · WinForms-установщик</sub>

<br>

## 🧩 Zapret Manager

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Inno_Setup-2E4B6B?style=flat-square&logo=inno-setup&logoColor=white" alt="Inno Setup"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">

Графическая обёртка для `zapret-discord-youtube` и `tg-ws-proxy`. Раньше приходилось держать открытой папку с кучей `.bat`-файлов и вспоминать, какой из них запускать. Теперь это одно окно: состояние службы, версия, активная стратегия, кнопки обновления.

- первый запуск полностью автоматический — компоненты скачиваются сами, без вопросов;
- движок определяется по версии: `winws2.exe` для zapret 2.x, `winws.exe` для старых, так что обновление zapret ничего не ломает;
- отдельная вкладка «Hosts-фиксы»: Discord-вложения и Spotify включаются в один клик, мои записи лежат отдельным блоком, остальной `hosts` не трогается;
- перед правкой `hosts` делается бэкап, после — сбрасывается DNS-кэш;
- обновления переживают лимит GitHub API в 60 запросов в час: три попытки на файл, проверка целостности архива, резервный путь;
- удаление вычищает службу, процессы, автозапуск и `%LOCALAPPDATA%`.

Есть установщик, portable-сборка и GitHub Actions, который собирает релиз по тегу.

<sub>Python · PyInstaller · Inno Setup · GitHub Actions</sub>

<br>

## 🌐 sites

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">

Маленькая свалка страниц: заголовки, вёрстка, эксперименты с CSS. Ничего серьёзного — просто иногда проще сверстать в блокноте, чем поднимать проект.

---

## Стек

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,python,html,css,git,github,cmake,linux,windows&theme=dark" alt="C++, Python, HTML, CSS, Git, GitHub, CMake, Linux, Windows">

</div>

Сейчас больше всего времени уходит на C++: хочу писать то, что работает быстро и без прослойки в виде интерпретатора. Python остаётся для быстрых вещей, которые нужно собрать за вечер.

---

## Статистика

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=sedachkaa&show_icons=true&hide_border=true&bg_color=0D1117&title_color=F7A63D&icon_color=F7A63D&text_color=C9CACC&include_all_commits=true" alt="GitHub stats">
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sedachkaa&layout=compact&hide_border=true&bg_color=0D1117&title_color=F7A63D&text_color=C9CACC&langs_count=8" alt="Top languages">

<br>

<img src="https://streak-stats.demolab.com?user=sedachkaa&hide_border=true&background=0D1117&ring=F7A63D&fire=F7A63D&currStreakLabel=F7A63D&sideLabels=C9CACC&dates=8B949E&currStreakNum=C9CACC&sideNums=C9CACC" alt="Streak">

</div>

---

## Связаться

<div align="center">

Открыт к вопросам по Sidelane и zapret-manager — пишите в Issues, там я вижу всё.<br>
Стим-друзья и те, кто хочет поиграть: **sedachkaa** в Steam.

<sub>Сделано между делом, без фреймворков и лишних зависимостей.</sub>

</div>

<!-- snake -->
<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sedachkaa/sedachkaa/main/WorkFlows/snake.svg">
  <img src="https://raw.githubusercontent.com/sedachkaa/sedachkaa/main/WorkFlows/snake.svg" alt="snake" width="100%">
</picture>
</div>
