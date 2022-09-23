This based on a standard install of FreeBSD 13.1

Handbook: https://docs.freebsd.org/en/books/handbook/

Edit `/etc/rc.conf` (add following), replace `ext_if` with your external and `int_if` with internal NIC   
***If you've already configured a NIC during install change that entry instead of adding another one for the same NIC***

    ifconfig_ext_if="SYNCDHCP"
    ifconfig_int_if="inet 192.168.4.1 netmask 255.255.255.0"

Next up is the firewall (pf)

Edit `/etc/rc.conf` (add)

    gateway_enable="YES"
    pf_enable="YES"
    pf_logd="YES"
    pf_rules="/etc/pf.conf"

Edit `/etc/sysctl.conf` (add)

    net.inet.ip.random_id=1
    net.inet.ip.portrange.first=1024

References: https://www.freebsd.org/cgi/man.cgi?query=inet&sektion=4 https://www.freebsd.org/cgi/man.cgi?query=ip&apropos=0&sektion=4   

Sample config: https://forums.freebsd.org/threads/generic-nat-firewall-pf-config-template.60144/ (ruleset is saved as /etc/pf.conf)  
Docmentation: man pf.conf , https://docs.freebsd.org/en/books/handbook/firewalls/ (31.3. PF)

Install a dhcpd server (a port of OpenBSD's):  
`pkg install dhcpd`

Copy sample config `dhcpd.conf.sample` in `/usr/local/etc` to `dhcpd.conf` and edit to your liking.  

A sample config can be found below:
```
##########################
#### Generic settings ####
##########################

# Set default lease to 23h (time to refresh)
default-lease-time 82800;

# Set default lease deadline to 24h
max-lease-time 86400;

# Set default domain-name
option domain-name "foo.home";

# Set nameservers
option domain-name-servers 192.168.4.1;

# This is the main DHCP server
authoritative;

# LAN
	subnet 192.168.4.0 netmask 255.255.255.0 {
		option routers 192.168.4.1;
		option broadcast-address 192.168.4.255;
		range 192.168.4.220 192.168.4.245;
	}

# Static IP for XXX
#	host fluffball {
#		hardware ethernet 00:27:19:1d:b3:bc;
#		fixed-address 192.168.4.15;
#	}
```
OpenBSD's dhcpd (server) supports in most cases the same syntax as ISC's. Refer to `man dhcpd.conf` for more documentation

Edit `/etc/rc.conf` (add) and replace `int_if` with your internal network card

    dhcpd_enable="YES"
    dhcpd_flags="-c /usr/local/etc/dhcpd.conf int_if"

Install a dns proxy/server (blocky):  
`pkg install blocky`

Blocky's `rc.d` script expects config file to be located at ```/usr/local/etc/blocky-config.yml```  
The sample file should get you going but you need to change Port to 192.168.4.1 in it.  
See https://0xerr0r.github.io/blocky/configuration/ for detailed documentation  

Edit `/etc/rc.conf` (add)  
`blocky_enable="YES"`  

Reference: https://docs.freebsd.org/en/books/handbook/config/index.html#config-tuning