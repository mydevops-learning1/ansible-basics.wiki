
---<br>
- name: Demo for SampleApp-Server<br>
  hosts: all<br>
  gather_facts: true<br>
  become: yes<br>
  become_method: sudo<br>
  tags: [jenkins]<br>
   
  tasks:<br>
    - name: Update the software package repository<br>
      yum:<br>
        name: "*"<br>
        update_cache: yes<br>
    - name: Install dependencies<br>
      package:<br>
        name: "{{ item }}"<br>
        state: present<br>
      with_items:<br>
        - java-1.8.0-openjdk<br>
        - git<br>
        - texlive-latex<br>
        - wget<br>
        - deltarpm<br>
    - name: Download jenkins repo<br>
      command: wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo<br>
    - name: Import Jenkins CI key<br>
      rpm_key:<br>
       key: https://pkg.jenkins.io/redhat-stable/jenkins.io.key<br>
       state: present<br>
    - name: Install Jenkins<br>
      yum:<br>
        name: "jenkins"<br>
        state: present<br>
    - name: Allow port 8080<br>
      shell: iptables -I INPUT -p tcp --dport 8080 -m state --state NEW,ESTABLISHED -j ACCEPT<br>
    - name: Start the server<br>
      service:<br>
        name: jenkins<br>
        state: started<br>
    - wait_for:<br>
        port: 8080<br>
        command: cat /var/lib/jenkins/secrets/initialAdminPassword<br>
    - name: Get Admin Password<br>
      become: yes<br>
      become_method: sudo<br>
      command: cat /var/lib/jenkins/secrets/initialAdminPassword<br>




![image](C:\Users\chitt\Pictures\devops-assignment screenshots)