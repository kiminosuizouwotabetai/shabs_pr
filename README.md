# Настраиваемый сайт на Nginx с Ansible

Один плейбук создаёт каталог сайта, HTML-страницу и конфигурацию Nginx.
Название сайта, каталог и порт задаются переменными:

```yaml
vars:
  app_name: shabs-new
  root_dir: "/var/www/{{ app_name }}"
  nginx_port: 8081
```

В репозитории:

```text
.
├── ansible.cfg
├── inventory.ini
├── playbook.yml
├── templates/
│   ├── index.html.j2
│   └── nginx.conf.j2
└── evidence/
```

`src` в задачах `template` указывает на существующие файлы
`templates/index.html.j2` и `templates/nginx.conf.j2`.

## Как это работает

1. `ansible.builtin.file` создаёт `{{ root_dir }}` до записи страницы.
2. `ansible.builtin.template` рендерит `index.html` — `app_name` попадает
   в `<title>`, `<h1>` и футер страницы.
3. `ansible.builtin.template` рендерит полный `server { ... }` в
   `/etc/nginx/sites-available/{{ app_name }}.conf`.
4. `ansible.builtin.file` создаёт симлинк в `sites-enabled`.
5. `nginx -t` проверяет конфигурацию.
6. `ansible.builtin.service` с `state: reloaded` перечитывает Nginx.

Запись в системные каталоги выполняется через `become: true`.
Перечитывание Nginx — обычная задача, а не handler, поэтому при каждом
запуске она показывает `changed`, даже если файлы не изменились.

## Сервер

Параметры подключения находятся только в `inventory.ini`:

```ini
[web]
ubuntu ansible_host=127.0.0.1 ansible_port=2222 ansible_user=kimino ansible_ssh_private_key_file=/home/kimino/.ssh/id_ed25519
```

Это учебный Ubuntu 24.04 в WSL, доступный по SSH. Пароль sudo в репозитории
не хранится — при необходимости используется `-K`.

## Запуск

```bash
# Проверка синтаксиса
ansible-playbook --syntax-check playbook.yml

# Предполагаемые изменения
ansible-playbook -K --check --diff playbook.yml

# Применение
ansible-playbook -K playbook.yml
```

## Смена параметров

В `playbook.yml` измените `app_name` и `nginx_port`. `root_dir` можно
оставить вычисляемым от `app_name`, как в текущей версии.

Первый запуск выполнялся со значениями:

```yaml
app_name: shabs
nginx_port: 8080
```

Затем переменные были изменены на:

```yaml
app_name: shabs-new
nginx_port: 8081
```

После повторного применения страница открывается на `8081`.

## Проверка через SSH-туннель

```bash
ssh -N -L 18081:127.0.0.1:8081 -p 2222 kimino@127.0.0.1
curl http://127.0.0.1:18081/
```

Локальный порт туннеля — `18081`, порт назначения — `8081`.

## Результаты

| Проверка | Результат |
|---|---|
| `--syntax-check` | `playbook: playbook.yml`, ошибок нет |
| Первый запуск | `ok=7 changed=5`, сайт `shabs` на `8080` |
| Страница `http://127.0.0.1:8080/` | `200 OK`, `X-App-Name: shabs` |
| Смена параметров | `shabs-new`, `8081` |
| Страница `http://127.0.0.1:8081/` | `200 OK`, `X-App-Name: shabs-new` |
| SSH-туннель `18081 → 8081` | `200 OK`, страница `shabs-new` |
| Повторный запуск | каталог, оба шаблона и симлинк — `ok`; reload — `changed` |
| Итог повторного запуска | `ok=7 changed=1` |
| Nginx | `active` |

Подробные логи и HTML-ответы — в каталоге [`evidence/`](evidence/).

Пароль sudo в файлах репозитория отсутствует.
