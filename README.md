# Bash-scripting

Учебные bash-скрипты для Linux.

| Скрипт | Что делает | Запуск |
|---|---|---|
| `useradd.sh` | управление пользователями и группами: добавить и удалить пользователя, создать и удалить группу, добавить в группу и убрать из неё. Нужен root | `sudo bash useradd.sh --help` |
| `wordlist_generator.sh` | генерирует wordlist по маске: типовые пароли, имена и бренды роутеров с цифрами. Результат — `final_wordlist.txt` | `bash wordlist_generator.sh` |
| `nmap_gobuster_wps.sh` | меню разведки: 1 — nmap (результат в `nmap_result.txt`), 2 — gobuster, 3 — WPS (пока не сделано) | `bash nmap_gobuster_wps.sh` |

> Только для своих систем и учебных стендов.