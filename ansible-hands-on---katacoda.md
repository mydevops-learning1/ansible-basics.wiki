**First hands on**

1. echo "[group1]" > myhosts
2. echo "host01 ansible_ssh_user=ubuntu" >> myhosts
3. ansible host01 -i myhosts -m service -a "name=sudo state=stopped"
4. ansible host01 -i myhosts -m service -a "name=sudo state=stared"
5. ansible host01 -i myhosts -m command -a "mkdir myRemoteFolder"
6. ansible host01 -i myhosts -m command -a "ls"<br><br><br>


**Fourth hands on - writing a playbook** <br><br>

--- <br>
**- name: Install nginx**<br>
    hosts: all<br>
    become: true<br>
    tasks:<br>
     - shell: apt-get upgrade -y; apt-get update<br>

**- name: Install nginx**<br>
    apt:<br>
      name: nginx<br>
      state: latest<br>

  **- name: Start NGiNX**<br>
    service:<br>
      name: nginx<br>
      state: started<br>

  **- name: Install PostgreSQL**<br>
    apt:<br>
      name: postgresql<br>
      state: latest<br>

  **- name: Start PostgreSQL**<br>
    service:<br>
      name: postgresql<br>
      state: started<br>
...