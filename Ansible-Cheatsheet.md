# Ansible

Variables :
`Ansible uses variables to help deal with differences between systems.`

Facts:
`Facts are information derived from speaking with your remote systems.`


Set ansible user example:
```
10.1.1.1 ansible_user=ansible
```

Set sudo password:
```
10.1.1.1 ansible_user=ansible ansible_sudo_pass=password
```

Check server Uptime
```
ansible -b -m shell -a "uptime"
```

Install package for ubuntu/debian
```
ansible -b -m apt -a "name=nginx state=present" webservers

-b, --become
           Use privilege escalation (specific one depends on become_method), this does not imply
           prompting for passwords.
-a 'ARGUMENTS', --args='ARGUMENTS'
    The ARGUMENTS to pass to the module.
```

User hostname
```
webserver1 ansible_host=10.1.1.1 ansible_user=ansible ansible_sudo_pass=password
```

Ansbile connections:
```
webserver1 ansible_host=10.1.1.1 ansible_user=ansible ansible_sudo_pass=password ansible_connection=ssh
```


Yum update or apt update:
```
ansible -b -m shell -a "apt update || yum update" all --ask-sudo-pass
```

apt upgrade if any update available:
```
ansible -b -m shell -a "apt update | grep upgradable && apt -y upgrade" debianservers --ask-sudo-pass
```

Update CentOS servers:
```
ansible -b -m shell -a "yum update -y" centosservers --ask-sudo-pass
```


###### Playbook example
```
---
- name: Install nginx
  hosts: 10.1.1.1
  become: true

  tasks:
  - name: Add epel-release repo
    yum:
      name: epel-release
      state: present

  - name: Install nginx
    yum:
      name: nginx
      state: present

  - name: Insert Index Page
    template:
      src: index.html
      dest: /usr/share/nginx/html/index.html

  - name: Start NGiNX
    service:
      name: nginx
      state: started
```
