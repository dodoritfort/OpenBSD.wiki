# Configurer PacketFilter

> nano /etc/pf.conf

```
#       $OpenBSD: pf.conf,v 1.54 2014/08/23 05:49:42 deraadt Exp $
#
# See pf.conf(5) and /etc/examples/pf.conf

## MACRO ##
ext_if = "em0"
port_ssh = "22"
port_ftp = "21"
set skip on lo
set limit table-entries 400000

## TABLES ##
table <ssh_abuse> persist
table <ftp_abuse> persist

## Protection contre l'usurpation de l'adresse IP  ##
antispoof for $ext_if

block return    # block stateless traffic
pass            # establish keep-state

# By default, do not permit remote connections to X11
block return in on ! lo0 proto tcp to port 6000:6010

## SSH - Anti BruteForce ##
block in log quick proto tcp from <ssh_abuse> to any port $port_ssh
pass in on $ext_if proto tcp to any port $port_ssh flags S/SA keep state (max-src-conn 5, max-src-conn-rate 5/60, $

## FTP - Anti BruteForce ##
block in log quick proto tcp from <ftp_abuse> to any port $port_ftp
pass in on $ext_if proto tcp to any port $port_ftp flags S/SA keep state (max-src-conn 5, max-src-conn-rate 5/60, $
```

Afficher les flux en temps réel
> tcpdump -n -e -ttt -i pflog0

Afficher les logs
> tcpdump -n -e -ttt -r /var/log/pflog

Afficher les IP de la blackliste
> pfctl -t ssh_abuse -T show

Pour supprimer une adresse IP de la blackliste
> pfctl -t ssh_abuse -T delete xxx.xxx.xxx.xxx

Vider les règles du pare feu
> pfctl -F all

Vérifier la configuration sans l'injecter
> pfctl -nf /etc/pf.conf

Recharger à chaud la configuration
> pfctl -f /etc/pf.conf

