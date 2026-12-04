# lighthouse-role

Ansible-роль для развёртывания веб-интерфейса **LightHouse** (лёгкий GUI для ClickHouse) и настройки веб-сервера **Nginx** для его обслуживания.

## Требования

* Ansible версии `2.14` и выше.
* Целевые хосты: Debian / Ubuntu.
* Доступ к GitHub с целевого хоста для клонирования репозитория LightHouse.

## Переменные роли

### Переменные по умолчанию (`defaults/main.yml`)

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `lighthouse_vcs` | `"https://github.com"` | URL Git-репозитория LightHouse. |
| `lighthouse_version` | `"master"` | Ветка, тег или коммит для клонирования. |
| `lighthouse_location_dir` | `"/var/www/lighthouse"` | Директория размещения файлов веб-приложения. |
| `lighthouse_nginx_port` | `80` | Порт, на котором Nginx принимает HTTP-запросы. |
| `lighthouse_nginx_server_name` | `"_"` | Значение директивы `server_name` виртуального хоста Nginx. |

### Внутренние переменные (`vars/main.yml`)

| Переменная | Значение | Описание |
| :--- | :--- | :--- |
| `lighthouse_packages` | `["git", "nginx"]` | Список устанавливаемых системных пакетов. |
| `lighthouse_nginx_conf_path` | `"/etc/nginx/conf.d/lighthouse.conf"` | Путь к файлу конфигурации виртуального хоста Nginx. |
| `lighthouse_nginx_user` | `"www-data"` | Владелец файлов сайта (пользователь Nginx). |

## Зависимости

Зависимости от других ролей отсутствуют.

## Пример использования

```yaml
---
- name: Install LightHouse
  hosts: lighthouse
  become: true
  vars:
    lighthouse_nginx_port: 8080
    lighthouse_nginx_server_name: "lighthouse.example.local"
  roles:
    - lighthouse-role
```

## Лицензия

MIT

