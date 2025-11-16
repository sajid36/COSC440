---

# Graylog 5 Installation Guide (Ubuntu 22.04 LTS)

This guide installs **MongoDB 6**, **Elasticsearch 7.x**, and **Graylog 5** on Ubuntu 22.04 LTS.

---

## 1. Update System

```bash
sudo apt update
```

---

## 2. Install Required Packages

```bash
sudo apt install apt-transport-https wget curl uuid-runtime ca-certificates gnupg2 -y
```

---

## 3. Install MongoDB 6.0

### Import MongoDB GPG Key

```bash
curl -sSL https://www.mongodb.org/static/pgp/server-6.0.asc -o mongoserver.asc

gpg --no-default-keyring --keyring ./mongo_key_temp.gpg --import ./mongoserver.asc

gpg --no-default-keyring --keyring ./mongo_key_temp.gpg --export > ./mongoserver_key.gpg

sudo mv mongoserver_key.gpg /etc/apt/trusted.gpg.d/
```

### Add MongoDB Repository

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/6.0 multiverse" \
| sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
```

### Install MongoDB

```bash
sudo apt update
sudo apt install mongodb-org -y

sudo systemctl enable --now mongod
sudo systemctl restart mongod.service
sudo systemctl status mongod
```

---

## 4. Install Elasticsearch 7.x

### Import Elasticsearch GPG Key

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch \
| sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```

### Add Elasticsearch Repository

```bash
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/7.x/apt stable main" \
| sudo tee /etc/apt/sources.list.d/elastic-7.x.list
```

### Install Elasticsearch

```bash
sudo apt update
sudo apt install elasticsearch -y
```

### Configure Elasticsearch

```bash
sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
cluster.name: graylog
action.auto_create_index: false
EOT
```

### Start Elasticsearch

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch
```

---

## 5. Install Graylog 5

### Add Graylog Repository

```bash
wget https://packages.graylog2.org/repo/packages/graylog-5.0-repository_latest.deb
sudo dpkg -i graylog-5.0-repository_latest.deb
```

### Install Graylog Server

```bash
sudo apt update
sudo apt install graylog-server -y
```

---

## 6. Configure Graylog

### Generate Password Secret

Run the following command to generate a 96 character secret key:

```bash
< /dev/urandom tr -dc A-Za-z0-9 | head -c96; echo
```

**Copy and save this value**. You will need it for the configuration file.

---

### Generate Hashed Admin Password

Choose an admin password (this will be the login password for Graylog) and generate its SHA-256 hash:

```bash
echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1
```

**Copy and save the generated hash**. This will also be added to the configuration file.

---

### Edit Graylog Configuration File

Open the Graylog server config file:

```bash
sudo nano /etc/graylog/server/server.conf
```

Add the two values you saved into the following fields:

```
password_secret = <paste your generated secret here>
root_password_sha2 = <paste your generated hashed password here>
```

Save the file and exit.

---


## 7. Start Graylog

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now graylog-server
sudo systemctl restart graylog-server
sudo systemctl status graylog-server
```

---
