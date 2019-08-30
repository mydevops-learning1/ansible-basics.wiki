**First hands on**

1. echo "[group1]" > myhosts
2. echo "host01 ansible_ssh_user=ubuntu" >> myhosts
3. ansible host01 -i myhosts -m service -a "name=sudo state=stopped"
4. ansible host01 -i myhosts -m service -a "name=sudo state=stared"
5. ansible host01 -i myhosts -m command -a "mkdir myRemoteFolder"
6. ansible host01 -i myhosts -m command -a "ls"


**Fourth hands on - writing a playbook** <br><br>

---
- name: Install nginx
  hosts: all

  become: true

  tasks:
  - shell: apt-get upgrade -y; apt-get update

  - name: Install nginx
    apt:
      name: nginx
      state: latest

  - name: Start NGiNX
    service:
      name: nginx
      state: started

  - name: Install PostgreSQL
    apt:
      name: postgresql
      state: latest

  - name: Start PostgreSQL
    service:
      name: postgresql
      state: started
...