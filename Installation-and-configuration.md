1. Create 2 centos instances (centos7) - say Master and Slave <br><br>

2. Go to Master instance and do the following : <br>
   * sudo yum install epel-release
   * sudo yum install ansible -y
   * ansible --version
   * sudo su - (to  go to root mode)
   * vi /etc/ssh/sshd_config
         ^ uncomment the **passwordauthentication: yes **and comment **passwordauthrntication: no**
         ^ esc + :wq
   * useradd ansible
   * passwd ansible
         ^ give some password of your choice
   * 