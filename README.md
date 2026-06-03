# Ansible Role: vector

## Описание
Роль для установки и настройки Vector — сбора и обработки логов.

## Скриншоты

### Скриншот 1: Установка molecule
![molecule install](screenshots/molecule_step1.png)

### Скриншот 2: Создание сценария molecule
![molecule init](screenshots/molecule_step2.png)

### Скриншот 3: Успешный запуск molecule test
![molecule test](screenshots/molecule_test_success.png)

### Скриншот 4: Успешный запуск tox
![tox success](screenshots/tox_success.png)

## Требования
- Ansible >= 2.16
- Ubuntu 20.04/22.04
- Podman или Docker

## Переменные роли

| Имя | Значение по умолчанию | Описание |
|-----|----------------------|----------|
| `vector_version` | `0.55.0` | Версия Vector для установки |
| `vector_config_dir` | `/etc/vector` | Путь к директории конфигурации Vector |

## Тестирование

```bash
pip install molecule molecule-podman pytest
molecule test
tox
```

## Пример плейбука

```yaml
- hosts: vector
  become: true
  vars:
    vector_version: "0.55.0"
  roles:
    - vector
```
