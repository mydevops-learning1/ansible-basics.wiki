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
         ^ esc + :wq!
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
