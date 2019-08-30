1. Create 2 centos instances (centos7) - say Master and Slave <br><br>

2. Go to Master instance and do the following : <br>
   * sudo yum install epel-release
   * sudo yum install ansible -y
   * ansible --version
   * sudo su - (to  go to root mode)
   * vi /etc/ssh/sshd_config<br>
         ^ uncomment the **passwordauthentication: yes** and comment **passwordauthrntication: no**<br>
         ^ esc + :wq<br>
   * useradd ansible
   * passwd ansible<br>
         ^ give some password of your choice<br>
   * vi /etc/sudoers <br>
         ^ add **ansible ALL=NOPASSWD: ALL** below the line **root ALL=(ALL) ALL** <br>
         ^ esc + :wq <br>
   * systemctl restart sshd <br> <br>

3. Go to Slave instance and do the following : <br>
   * sudo su - (to  go to root mode)
   * vi /etc/ssh/sshd_config<br>
         ^ uncomment the **passwordauthentication: yes** and comment **passwordauthrntication: no**<br>
         ^ esc + :wq<br>
   * useradd ansible
   * passwd ansible<br>
         ^ give some password of your choice<br>
   * vi /etc/sudoers <br>
         ^ add **ansible ALL=NOPASSWD: ALL** below the line **root ALL=(ALL) ALL** <br>
         ^ esc + :wq!
   * systemctl restart sshd <br> <br>

4. Goto Master instance <br>
    * sudo su ansible
    * cd ~
    * ssh-keygen  (press enter 3 times to generate the id_rsa and id_rsa.pub keys)
    * ssh-copy-id -i ansible@xx.xx.xx.xx (ip address of slave)
    * vi /etc/ansible/hosts <br>
        ^ enter the slave ip <br>
        ^ esc + :wq  <br> <br>

5. ansible -m ping <slaveip> <br>

**if you get a sucess message, then the connection is establed**
