1. [Install Raspbian](https://www.raspberrypi.org/documentation/installation/installing-images/) on the SD cards for each Raspberry Pi
1. Configure WiFi or Ethernet connection for Main Pi
1. Configure Main Pi as a DHCP server
1. [Push multicast routes via DHCP](https://ercpe.de/blog/pushing-static-routes-with-isc-dhcp-server)
1. [Configure Main Pi as a gateway](http://qcktech.blogspot.com/2012/08/raspberry-pi-as-router.html)
1. Boot tiles and setup static IPs in DHCP server for each tile
1. [Install the PiWall Software](http://www.piwall.co.uk/information/installation) on the Main Pi and all the tiles
1. Add `.pitile` to each tile
1. [Install PiWallControl](https://github.com/apowers313/piwallcontrol)

## Configure WiFi
- `lsusb` - make sure WiFi USB adapter is recognized
- `lsmod` - make sure WiFi USB adapter driver is loaded
- `iwconfig` - make sure wireless is available
- `sudo vi /etc/network/interfaces` - setup network interface (examples below)

Example WiFi DHCP Config

> auto wlan0<br>
> allow-hotplug wlan0<br>
> iface wlan0 inet manual<br>
> wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf<br>

Example WiFi Static IP Config

> auto wlan0<br>
> iface wlan0 inet static<br>
>    address 10.100.100.8<br>
>    netmask 255.255.255.0<br>
>    gateway 10.100.100.1<br>
>    broadcast 10.100.100.255<br>
>    network 10.100.100.0<br>
> wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

- `sudo vi /etc/wpa_supplicant/wpa_supplicant.conf` - setup WiFi SSID and password (example below)

Example WPA config

>network={<br>
>ssid="_SSID_"<br>
>proto=RSN<br>
>key_mgmt=WPA-PSK<br>
>pairwise=CCMP TKIP<br>
>group=CCMP TKIP<br>
>psk="_WPA_SHARED_KEY_"<br>
>}

- `sudo reboot`

## Configure Ethernet

- `sudo vi /etc/network/interfaces` - setup network interface (examples below)

>auto eth0<br>
>iface eth0 inet static<br>
>    address 172.16.0.1<br>
>    netmask 255.255.255.0<br>
>    broadcast 172.16.0.255<br>
>    network 172.16.0.0<br>
>    up route add -net 224.0.0.0 netmask 240.0.0.0 eth0<br>
><br>
>auto eth1<br>
>iface eth1 inet static<br>
>    address 10.100.100.8<br>
>    netmask 255.255.255.0<br>
>    gateway 10.100.100.1<br>
>    broadcast 10.100.100.255<br>
>    network 10.100.100.0<br>

- `sudo reboot`

## Configure DHCP Server

- `sudo apt-get install isc-dhcp-server`
- `sudo vi /etc/dhcp/dhcpd.conf` - example below

>option domain-name "yourdomain";<br>
>option domain-name-servers 75.75.75.75, 75.75.76.76;<br>
><br>
>subnet 172.16.0.0 netmask 255.255.255.0 {<br>
>  range 172.16.0.100 172.16.0.199;<br>
>  option routers 172.16.0.1;<br>
>  option broadcast-address 172.16.0.255;<br>
>  default-lease-time 600;<br>
>  max-lease-time 7200;<br>
>}

- `sudo vi /etc/default/isc-dhcp-server`

>DHCPD_CONF=/etc/dhcp/dhcpd.conf<br>
>DHCPD_PID=/var/run/dhcpd.pid<br>
>INTERFACES="eth0"<br>

- `sudo service isc-dhcp-server restart`

## Push Multicast Routes by DHCP

- `sudo vi /etc/dhcp/dhcpd.conf`

>option rfc3442-classless-static-routes code 121 = array of integer 8;<br>
><br>
>option rfc3442-classless-static-routes   0,    172, 16, 0, 1,<br>
>                                           3,   224,          0, 0, 0, 0;<br>

## Set Static DHCP IPs for Tiles

- `sudo vi /etc/dhcp/dhcpd.conf`

>subnet 172.16.0.0 netmask 255.255.255.0 {<br>
> ...<br>
>  group {<br>
>    host hydrogen {<br>
>      hardware ethernet b8:27:eb:4f:f5:1c;<br>
>      fixed-address 172.16.0.11;<br>
>    }<br>
>    host helium {<br>
>      hardware ethernet b8:27:eb:7b:48:ce;<br>
>      fixed-address 172.16.0.12;<br>
>    }<br>
>    host lithium {<br>
>      hardware ethernet b8:27:eb:db:ce:31;<br>
>      fixed-address 172.16.0.13;<br>
>    }<br>
>    host beryllium {<br>
>      hardware ethernet b8:27:eb:ff:f5:1c;<br>
>      fixed-address 172.16.0.14;<br>
>    }<br>
>  }<br>
> ...<br>
>}<br>

## Example .pitile

>[tile]<br>
>id=pi1