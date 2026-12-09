# ЛР 3. Ansible + Caddy

## Задача
На целевом сервере установить Ansible и вебсервер Caddy

## Ход работы

### Часть 1. Установка и настройка Ansible

Установила Ansible и создала директорию ansible_lab, в которой и работала дальше
![p](photos/1_installation_ansible.png)

Ansible подключился к localhost
![p](photos/2_ansible_success.png)

Через Ansible создаю, проверяю и после удаляю файл. Проверила после точность удаления файла
![p](photos/3_ansible_test.png)

### Часть 2. Установка Caddy

Установила Caddy и пакет tree
![p](photos/4_caddy_tree.png)

Создала плейбук в roles/caddy_deploy/tasks/main.yml, его конфигурацию в основной рабочей директории этой лабораторной и запустила
![p](photos/5_caddy_running.png)

### Часть 3. Домен и настройка Caddyfile
Домен был получен, по терминалу запуск проходил без ошибок (failed=0), но сам интерфейс в браузере не отображался

????
![p](photos/duck.png)

![p](photos/6_server_running.png)

### Задание 1

Создала новый плейбук в roles/caddy_deploy/tasks/
![p](photos/8_yml_file_task_1.png)


```
---
- name: Create, modify and delete a file
  hosts: my_servers
  connection: local
  gather_facts: false

  tasks:
    # 1
    - name: Create test.txt
      ansible.builtin.shell:
        cmd: echo test_file_content > "$HOME/test.txt"

    # 2
    - name: Check file content
      ansible.builtin.command:
        cmd: cat "$HOME/test.txt"
      register: file_content

    - name: Show file content
      ansible.builtin.debug:
        var: file_content.stdout

    # 3
    - name: Modify file content
      ansible.builtin.shell:
        cmd: echo "cats rule the world" > "$HOME/test.txt"

    # 4
    - name: Delete test.txt
      ansible.builtin.file:
        path: home/liudmila2/test.txt
        state: absent
```
В плейбуке по шагам: создание, проверка содержимого, изменение и удаление. Для этого используются модули `shell` (запись и изменение текста), `command` (чтение файла), `debug` (вывод результата) и `file` (удаление файла).

После выполнила файл и проверила его наличие в системе
![p](photos/9_result_task_1.png)

### Задание 2а
(выполнялось другим членом команды, на другом устройстве посредством WSL, все пункты до были также выполнены по гайду)

#### Изменение шаблона конфигурации (roles/caddy_deploy/templates/Caddyfile.j2)
В шаблон был добавлен новый корневой каталог сайта (/var/www/LabaSite), а конфигурация расширена директивой header, добавляющей заголовок X-Custom-Lab ко всем ответам сервера:
<img width="567" height="378" alt="image" src="https://github.com/user-attachments/assets/efa6bd81-5da3-4419-b8f8-9abb3a95fe68" />

#### Добавление задач в роль (roles/caddy_deploy/tasks/main.yml)
Перед генерацией конфигурационного файла из шаблона были добавлены две новые задачи: создание директории /var/www/LabaSite с помощью модуля file и создание index.html с помощью модуля copy:

<img width="777" height="671" alt="Снимок экрана 2026-12-08 233854" src="https://github.com/user-attachments/assets/4de6af81-2a65-4bef-b965-a0fe453994ad" />

Запускаем обновленный плейбук

<img width="1862" height="850" alt="image" src="https://github.com/user-attachments/assets/5733c5e6-61c6-493c-9359-c85c38183993" />

Проверяем наличие добавленного HTTP-заголовка в ответе сервера с помощью утилиты curl

<img width="568" height="282" alt="image" src="https://github.com/user-attachments/assets/eb5cb8ef-dce3-4d2e-bf54-8ac349fbe613" />

Открываем адрес https://localhost в браузере и убеждаемся, что отображается созданная страница

(Так как лабораторная работа выполнялась локально (в среде WSL), привязка бесплатного домена на DuckDNS и выпуск публичного сертификата технически невозможны из-за отсутствия внешнего IP и нахождения машины за NAT.)

<img width="782" height="180" alt="Снимок экрана 2026-12-08 235144" src="https://github.com/user-attachments/assets/474585ed-8398-42cf-aaa5-b80f8e6f5c5c" />

