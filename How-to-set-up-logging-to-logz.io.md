Example for leap-node running via systemd. Could be applied to any process 

## Change systemd config for leap-node to log to file

> Skip this step if your process already writing to file

```
mkdir ~/logs
sudo nano /etc/systemd/system/leap-node.service
... set up to redirect output to /home/ubuntu/logs/leap-node.log. 
E.g. set to `/bin/sh -c 'exec /usr/local/bin/leap-node --p2pPort=46691 --rpcaddr=0.0.0.0 --rpcport=8645 --wsaddr=0.0.0.0 --wsport=8646 --config=http://node2.testnet.leapdao.org:8645 >>/home/ubuntu/logs/leap-node.log 2>&1'`
sudo systemctl daemon-reload && sudo service leap-node restart
```

## Set up filebeat

```
wget https://raw.githubusercontent.com/logzio/public-certificates/master/COMODORSADomainValidationSecureServerCA.crt
sudo mkdir -p /etc/pki/tls/certs
sudo mv COMODORSADomainValidationSecureServerCA.crt /etc/pki/tls/certs/
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.6.0-amd64.deb
sudo dpkg -i filebeat-6.6.0-amd64.deb
sudo nano /etc/filebeat/filebeat.yml
... paste filebeat config from logz.io. MAke sure it points to /home/ubuntu/logs/leap-node.log
sudo service filebeat restart
```

## Set up logrotate

```
sudo echo "
/home/ubuntu/logs/leap-node.log {
  rotate 7
  daily
  compress
}
" | sudo tee /etc/logrotate.d/leap-node > /dev/null
```