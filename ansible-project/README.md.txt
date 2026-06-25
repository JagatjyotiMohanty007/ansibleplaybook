Project Structure
ansible-project/
│
├── inventory.ini
├── site.yml
├── webserver.yml
├── users.yml
├── variables.yml
├── templates/
│   └── index.html.j2
└── README.md
1. inventory.ini
[webservers]
server1 ansible_host=192.168.1.100
server2 ansible_host=192.168.1.101

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
2. variables.yml
---
web_package: nginx
web_service: nginx
app_user: devopsuser
3. site.yml (Main Playbook)
---
- import_playbook: users.yml
- import_playbook: webserver.yml
4. users.yml
---
- name: Create Application User
  hosts: webservers
  become: yes

  vars_files:
    - variables.yml

  tasks:

    - name: Create User
      user:
        name: "{{ app_user }}"
        shell: /bin/bash
        state: present

    - name: Add SSH Directory
      file:
        path: "/home/{{ app_user }}/.ssh"
        state: directory
        owner: "{{ app_user }}"
        group: "{{ app_user }}"
        mode: '0700'
5. webserver.yml
---
- name: Configure Nginx Web Server
  hosts: webservers
  become: yes

  vars_files:
    - variables.yml

  tasks:

    - name: Install Nginx
      package:
        name: "{{ web_package }}"
        state: present

    - name: Start Nginx Service
      service:
        name: "{{ web_service }}"
        state: started
        enabled: yes

    - name: Deploy Website
      template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html

    - name: Open HTTP Port
      firewalld:
        service: http
        permanent: true
        state: enabled
        immediate: yes
      ignore_errors: yes
6. templates/index.html.j2
<!DOCTYPE html>
<html>
<head>
    <title>Ansible Deployment</title>
</head>
<body>
    <h1>Welcome to Ansible Automation</h1>
    <p>Server: {{ inventory_hostname }}</p>
</body>
</html>
7. Playbook with Loops, Conditions and Handlers
---
- name: Advanced Ansible Example
  hosts: webservers
  become: yes

  vars:
    packages:
      - git
      - curl
      - vim

  tasks:

    - name: Install Multiple Packages
      package:
        name: "{{ item }}"
        state: present
      loop: "{{ packages }}"

    - name: Copy Configuration File
      copy:
        src: app.conf
        dest: /etc/app.conf
      notify:
        - Restart Service

  handlers:

    - name: Restart Service
      service:
        name: nginx
        state: restarted
8. Gather System Information
---
- name: Gather Facts
  hosts: all

  tasks:

    - name: Display OS Information
      debug:
        msg: "{{ ansible_distribution }} {{ ansible_distribution_version }}"

    - name: Display IP Address
      debug:
        msg: "{{ ansible_default_ipv4.address }}"
9. Deploy Docker Using Ansible
---
- name: Install Docker
  hosts: webservers
  become: yes

  tasks:

    - name: Install Docker
      package:
        name: docker
        state: present

    - name: Start Docker
      service:
        name: docker
        state: started
        enabled: yes

    - name: Run Nginx Container
      docker_container:
        name: nginx_container
        image: nginx:latest
        state: started
        ports:
          - "80:80"
Run Commands
ansible -i inventory.ini all -m ping

ansible-playbook -i inventory.ini site.yml

ansible-playbook -i inventory.ini webserver.yml

ansible-playbook -i inventory.ini users.yml