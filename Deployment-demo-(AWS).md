# This deployment method is meant thoroughly for demonstration purposes, not for prod!

## Hardware config (AWS stack):
At least AWS t2.medium EC2 instance is required!

**Warning (!)** free tier t2.micro is NOT enough to launch the application (due to RAM limitations);

Make sure that EC2 instance has public IP and corresponding security groups rules:

Inbound rules allowing

* Port 80, from 0.0.0.0, HTTP
* Port 22, from your IP (SSH)

### EC2 User Data

On EC2 instance create time, populate User Data with the script

`#!/bin/bash`

`# Upgrade & install software`
`sudo apt-get update && sudo apt-get install -y awscli unzip`

`# Install Docker`
`sudo curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh get-docker.sh`

`# Create a directory for your app`

`sudo mkdir -p /home/e-ratos`

`sudo mkdir -p /home/e-ratos/database`

`sudo chown -R $USER:$USER /home/e-ratos/database`

### Upload docker-compose.yaml [link](https://github.com/Popov85/e-ratos/blob/main/docker-compose.yaml) and .env file
* You can use any means to upload files into e-ratos folder Remmina, S3 bucket, SSH etc.
* cd inside folder e-ratos, invoke the following command:

 `docker compose up -d`

* Done
