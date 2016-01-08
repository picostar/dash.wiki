Welcome to the dash wiki!

vi into /etc/config/firewal and this config rule;

config rule
  option src              lan  
  option dest             wan  
  option src_mac          00:00:00:00:00:00  <- your dash mac address  
  option target           REJECT  


tcpdump -vv -e -i br-lan ether host 74:75:48:b5:bf:ae

tcpdump -e -i br-lan arp
