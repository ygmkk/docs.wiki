sudo route -n 

sudo route del -net 10.0.32.0 netmask 255.255.240.0 gw 0.0.0.0

sudo ifconfig docker0 down

sudo apt-get install bridge-utils

sudo brctl delbr docker0
