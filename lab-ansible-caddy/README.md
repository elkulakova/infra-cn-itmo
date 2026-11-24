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
