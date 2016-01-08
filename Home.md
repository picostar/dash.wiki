Welcome to the dash wiki!

idea borrowed from here; https://medium.com/@edwardbenson/how-i-hacked-amazon-s-5-wifi-button-to-track-baby-data-794214b0bdd8#.kbscrwkhz

did not like that it was connected to a computer

setup your dash button as instructed from Amazon.... DO NOT DO THE LAST STEP OF SELECTING A PRODUCT.... the dash button is configured

let's block the mac address at the router;

vi into /etc/config/firewal and this config rule;

config rule
  option src              lan  
  option dest             wan  
  option src_mac          00:00:00:00:00:00  <- your dash mac address  
  option target           REJECT  


tcpdump -vv -e -i br-lan ether host 74:75:48:b5:bf:ae

tcpdump -e -i br-lan arp
