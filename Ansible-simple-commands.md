# Ansible simple commands

Check server Uptime
```
ansible -b -m shell -a "uptime"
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
