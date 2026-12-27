# ansible_practice_1.4
### Имитация серверов
```
docker run -d --name vm-1 -p 2221:22 ubuntu:22.04 bash -c " \
  apt update && \
  apt install -y openssh-server sudo python3 && \
  mkdir -p /var/run/sshd && \
  useradd -m -s /bin/bash -G sudo ansible && \
  echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers && \
  mkdir -p /home/ansible/.ssh && \
  echo '$(cat ~/.ssh/id_ed25519.pub)' > /home/ansible/.ssh/authorized_keys && \
  chown -R ansible:ansible /home/ansible/.ssh && \
  chmod 700 /home/ansible/.ssh && \
  chmod 600 /home/ansible/.ssh/authorized_keys && \
  /usr/sbin/sshd -D"

```
```
docker run -d --name vm-2 -p 2222:22 ubuntu:22.04 bash -c " \
  apt update && \
  apt install -y openssh-server sudo python3 && \
  mkdir -p /var/run/sshd && \
  useradd -m -s /bin/bash -G sudo ansible && \
  echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers && \
  mkdir -p /home/ansible/.ssh && \
  echo '$(cat ~/.ssh/id_ed25519.pub)' > /home/ansible/.ssh/authorized_keys && \
  chown -R ansible:ansible /home/ansible/.ssh && \
  chmod 700 /home/ansible/.ssh && \
  chmod 600 /home/ansible/.ssh/authorized_keys && \
  /usr/sbin/sshd -D"

```
### inventory
```
[netology_servers]
vm-1 ansible_host=127.0.0.1 ansible_port=2221
vm-2 ansible_host=127.0.0.1 ansible_port=2222

[netology_servers:vars]
ansible_user=ansible

```
### homework.yaml
```
- name: netology-ml
  hosts: netology_servers
  become: true
  vars:
    packages:
      - net-tools
      - git
      - tree
      - htop
      - mc
      - vim
    users_list:
      - devops_1
      - test_1

  tasks:
    - name: Проверка через метод ping доступность хостов
      ansible.builtin.ping:

    - name: Использование update и установка пакетов из vars
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present
        update_cache: true

    - name: Копирование текстового файла test.txt
      ansible.builtin.copy:
        src: test.txt
        dest: /tmp/test.txt
        mode: '0644'

    - name: Создание групп пользователей в цикле
      ansible.builtin.group:
        name: "{{ item }}"
        state: present
      loop: "{{ users_list }}"

    - name: Создание пользователей и домашних директорий в цикле
      ansible.builtin.user:
        name: "{{ item }}"
        group: "{{ item }}"
        create_home: true
        home: "/home/{{ item }}"
        shell: /bin/bash
        state: present
      loop: "{{ users_list }}"

```
### Выполнение плейбук
```
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory homework.yaml

```
### Лог выполнения плейбук
```

/opt/homebrew/Cellar/ansible/15.1.0/libexec/lib/python3.15/site-packages/ansible/_internal/_ssh/_ssh_agent.py:17: CryptographyDeprecationWarning: DSA is deprecated and support will be removed in a future release. Use a more modern signature algorithm.
  from cryptography.hazmat.primitives.asymmetric.dsa import (

PLAY [netology-ml] ***********************************************************************************************************************************************************************************

TASK [Gathering Facts] *******************************************************************************************************************************************************************************
[WARNING]: Host 'vm-2' is using the discovered Python interpreter at '/usr/bin/python3.10', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.22/reference_appendices/interpreter_discovery.html for more information.
ok: [vm-2]
[WARNING]: Host 'vm-1' is using the discovered Python interpreter at '/usr/bin/python3.10', but future installation of another Python interpreter could cause a different interpreter to be discovered. See https://docs.ansible.com/ansible-core/2.22/reference_appendices/interpreter_discovery.html for more information.                                                                                
ok: [vm-1]

TASK [Проверка через метод ping доступность хостов] **************************************************************************************************************************************************
ok: [vm-1]
ok: [vm-2]

TASK [Использование update и установка пакетов из vars] **********************************************************************************************************************************************
ok: [vm-1]
ok: [vm-2]

TASK [Копирование текстового файла test.txt] *********************************************************************************************************************************************************
ok: [vm-2]
ok: [vm-1]

TASK [Создание групп пользователей в цикле] **********************************************************************************************************************************************************
ok: [vm-2] => (item=devops_1)
ok: [vm-1] => (item=devops_1)
ok: [vm-1] => (item=test_1)
ok: [vm-2] => (item=test_1)

TASK [Создание пользователей и домашних директорий в цикле] ******************************************************************************************************************************************
ok: [vm-1] => (item=devops_1)
ok: [vm-2] => (item=devops_1)
ok: [vm-1] => (item=test_1)
ok: [vm-2] => (item=test_1)

PLAY RECAP *******************************************************************************************************************************************************************************************
vm-1                       : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
vm-2                       : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

```