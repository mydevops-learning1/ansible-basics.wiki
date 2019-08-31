**First hands on**

1. echo "[group1]" > myhosts
2. echo "host01 ansible_ssh_user=ubuntu" >> myhosts
3. ansible host01 -i myhosts -m service -a "name=sudo state=stopped"
4. ansible host01 -i myhosts -m service -a "name=sudo state=stared"
5. ansible host01 -i myhosts -m command -a "mkdir myRemoteFolder"
6. ansible host01 -i myhosts -m command -a "ls"<br><br><br>


**Third hands on - when clause**<br>

step1 <br>
ensure you are in the directory   /home/scrapbook/tutorial <br>
ansible host01  -i myhosts -m command -a "mkdir /home/ubuntu/folder1"<br><br>

step 2<br>
touch somefile.j2<br><br>

stpe 3<br>
---<br>
- name: copy file from source to destination<br>
  hosts: all<br>
  become: true<br>
  tasks:<br>
    - name: Check that the somefile.j2 exists<br>
      stat:<br>
        path: /home/ubuntu/folder1<br>
      register: stat_result<br>

    - name: Copy the file, if it doesnt exist already<br>
      template:<br>
        src: /home/scrapbook/tutorial/somefile.j2<br>
        dest: /home/ubuntu/folder1<br>
      when: stat_result.stat.exists == False<br><br>

step 4<br>
click continue button<br><br><br>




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