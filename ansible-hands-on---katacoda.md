**First hands on**

1. echo "[group1]" > myhosts
2. echo "host01 ansible_ssh_user=ubuntu" >> myhosts
3. ansible host01 -i myhosts -m service -a "name=sudo state=stopped"
4. ansible host01 -i myhosts -m service -a "name=sudo state=stared"
5. ansible host01 -i myhosts -m command -a "mkdir myRemoteFolder"
6. ansible host01 -i myhosts -m command -a "ls"