
Проєкт реалізує автоматизоване розгортання системи OpenHAB за допомогою Ansible та Docker.

Реалізовано:
- автоматизоване розгортання OpenHAB;
- управління конфігурацією;
- зберігання секретів за допомогою Ansible Vault;
- розгортання двох незалежних OpenHAB-інстансів;
- розподіл ролей Master / Slave;
- балансування навантаження через NGINX;
- послідовне оновлення інстансів;
- перевірки доступності сервісів;
- механізм відкату;
- ідемпотентне виконання Ansible Playbooks.

## Що було використано
- Docker
- Docker Compose
- Ansible
- community.docker collection
- OpenHAB 4.3.6
- NGINX
- Jinja2
- Ansible Vault
- Git

## Структура

```text
.
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   ├── group_vars/
│   ├── playbooks/
│   └── roles/
├── docker/
│   ├── docker-compose.yml
│   └── ansible/
│       └── Dockerfile
├── runtime/
├── .gitignore
└── README.md
```

## Architecture
Система складається з таких компонентів:
1. **Ansible Controller** виконує автоматизацію розгортання.
2. **OpenHAB Master** перший екземпляр OpenHAB.
3. **OpenHAB Slave** другий екземпляр OpenHAB.
4. **NGINX Load Balancer** розподіляє HTTP-запити між OpenHAB-інстансами.

Усі контейнери підключені до спільної Docker-мережі `openhab-net`.

## Installation and Deployment
### Build Ansible Controller

```bash
docker compose -f docker/docker-compose.yml build ansible
```

### Configure Ansible Vault
Створити або підготувати файл `ansible/group_vars/vault.yml`, після чого зашифрувати його:

```bash
docker compose -f docker/docker-compose.yml run --rm ansible ansible-vault encrypt ansible/group_vars/vault.yml
```

### Deploy infrastructure
```bash
docker compose -f docker/docker-compose.yml run --rm -it ansible ansible-playbook --ask-vault-pass ansible/playbooks/deploy.yml
```

##  Доступ

| Component | URL |
|---|---|
| OpenHAB Master | http://localhost:8080 |
| OpenHAB Slave | http://localhost:8081 |
| NGINX Load Balancer | http://localhost:8088 |

## 7. Validation
Для перевірки доступності OpenHAB та NGINX:

```bash
docker compose -f docker/docker-compose.yml run --rm -it ansible ansible-playbook ansible/playbooks/validate.yml
```

## Rolling Update
Для послідовного оновлення OpenHAB-інстансів:

```bash
docker compose -f docker/docker-compose.yml run --rm -it ansible ansible-playbook --ask-vault-pass ansible/playbooks/rolling_update.yml -e requested_openhab_image=openhab/openhab:4.3.6
```

## Безпека
- Секретні змінні зберігаються в Ansible Vault.
- Зашифрований `vault.yml` виключений із Git через `.gitignore`.
- Пароль Vault не повинен публікуватися в репозиторії.

## Verification Results
Під час тестування проєкту перевірено:
- успішне розгортання двох OpenHAB-контейнерів;
- доступність обох OpenHAB HTTP endpoints;
- доступність NGINX Load Balancer;
- наявність Master / Slave labels;
- успішне виконання Rolling Update;
- повторний запуск Deployment без змін (`changed=0`);
- відсутність помилок під час фінальної перевірки (`failed=0`).

  ## ШІ
ШІ під час виконання завдання не використовувався. 
