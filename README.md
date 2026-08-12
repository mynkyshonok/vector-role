Role Name
=========

vector-role

Роль развертывания Vector

- Скачивание Vector версии указанной в переменной "vector_version"
- Создание директории для распаковки Vector
- Распаковка Vector
- Копирование бинарника
- Создание папки с конфигом
- Создание директории для данных Vector
- Копирование конфига Vector из Jinja2 шаблона
- Копирование systemd unit-файл для Vector
- Активация и запуск сервиса Vector

Role Variables
--------------

vector_version


Example Playbook
----------------

    - hosts: vector
      become: yes
      roles:
         - vector-role


Author Information
------------------

Tym Khalkh.