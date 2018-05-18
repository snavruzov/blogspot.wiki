# Install
```
sudo apt-get install supervisor
```
# Config
```
nano /etc/supervisor/conf.d/eth_app.conf
```

### Config example
```
[program:gtp_node30300]
command=geth --verbosity 3 --rpccorsdomain "*" --rpc --rpcaddr 0.0.0.0 --rpcport 7575 --datadir /home/ubuntu/dcode_eth/shipme --unlock "0xA0C23f51C29641e2869961922F9b5$
directory=/home/ubuntu/dcode_eth/shipme/
user=ubuntu
autostart=true
autorestart=false
stdout_logfile=/tmp/gtp0.log
redirect_stderr=true

[program:gtp_node30301]
command=geth --verbosity 3 --rpccorsdomain "*" --datadir /home/ubuntu/dcode_eth/shipme1 --unlock "0x52b35ab05DbE9484b3c086Dc0368991Bf527b614" --password /home/ubuntu/d$
directory=/home/ubuntu/dcode_eth/shipme1/
user=ubuntu
autostart=true
autorestart=false
stdout_logfile=/tmp/gtp1.log
redirect_stderr=true

[program:gtp_node30302]
command=geth --verbosity 3 --rpccorsdomain "*" --datadir /home/ubuntu/dcode_eth/shipme2 --unlock "0xADa9890905008138b396864D73e46A026E246175" --password /home/ubuntu/d$
directory=/home/ubuntu/dcode_eth/shipme2/
user=ubuntu
autostart=true
autorestart=false
stdout_logfile=/tmp/gtp2.log
redirect_stderr=true
```
# Run
```
sudo supervisord
```
# Handle APP process
```
sudo supervisorctl stop|start gtp_node30302
```

