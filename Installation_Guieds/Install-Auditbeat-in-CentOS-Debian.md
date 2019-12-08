# Install Auditbeat on CentOS and Debian
##### What is Auditbeat
According to `elastic.co`:

> Collect your Linux audit framework data and monitor the integrity of your files. Auditbeat ships these events in real time to the rest of the Elastic Stack for further analysis.

##### Attention

``Before start, Check your servers hostnames are unique``

#### Download auditbeat
Get latest version of Auditbeat here:
```
https://www.elastic.co/downloads/beats/auditbeat
```

With the following commands download the Auditbeat:

`Debian version(deb)`
```
wget https://artifacts.elastic.co/downloads/beats/auditbeat/auditbeat-7.0.1-amd64.deb
sudo dpkg -i auditbeat-7.0.1-amd64.deb

```

`Redhat version(rpm)`
```
wget https://artifacts.elastic.co/downloads/beats/auditbeat/auditbeat-7.0.1-x86_64.rpm
sudo rpm -vi auditbeat-7.0.1-x86_64.rpm
```

#### Change  config
After installation, add Kibana, Elasticsearch and Logstash IP to Auditbeat configuration file:
```
vim /etc/auditbeat/auditbeat.yml
```
Find `output.elasticsearch` and change ```hosts``` value to elasticsearch IP or FQDN:
```
output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["localhost:9200"]
```
Repeat this to find and change `Kibana` and `Logstash` IP or FQDN.
For `Kibana` find `setup.kibana` and for `Logstash` find `output.logstash`

#### Start service
After everything is done, let's start service.
```
systemctl start auditbeat
```
To Start automatically when the OS starts enable it.
#### Enable service
```
systemctl enable auditbeat
```
