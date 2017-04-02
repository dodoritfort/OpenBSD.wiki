# Configurer le DNS Unbound avec cache

> ftp -o /var/unbound/etc/root.hints ftp://FTP.INTERNIC.NET/domain/named.cache

> nano /etc/monthly.local

```
# Télécharge la liste des DNS Root pour Unbound
ftp -o /var/unbound/etc/root.hints ftp://FTP.INTERNIC.NET/domain/named.cache
```

> unbound-anchor -u _unbound -a "/var/unbound/db/root.key" 

Vérifier le nombre de coeurs du CPU utilisé.

> sysctl hw.ncpu

> sysctl hw.ncpufound

```
# sysctl hw.ncpu
hw.ncpu=4
# sysctl hw.ncpufound
hw.ncpufound=4
```

Nous pourrons donc spécifier dans le fichier de configuration que notre processeur est composé de 4 coeurs.

> nano /var/unbound/etc/unbound.conf

```
# $OpenBSD: unbound.conf,v 1.7 2016/03/30 01:41:25 sthen Exp $

server:
        # Nombre de coeurs sur le CPU
        num-threads: 4

        interface: 127.0.0.1
        #interface: 127.0.0.1@5353      # listen on alternative port
        interface: ::1
        #do-ip6: no
        do-ip4: yes
        do-ip6: yes
        do-udp: yes
        do-tcp: yes

        # override the default "any" address to send queries; if multiple
        # addresses are available, they are used randomly to counter spoofing
        #outgoing-interface: 192.0.2.1
        #outgoing-interface: 2001:db8::53

        # Fichier à récupérer sur ftp://FTP.INTERNIC.NET/domain/named.cache
        root-hints: "/var/unbound/etc/root.hints"

        access-control: 0.0.0.0/0 refuse
        access-control: 127.0.0.0/8 allow
        access-control: ::0/0 refuse
        access-control: ::1 allow

        harden-below-nxdomain: yes
        harden-dnssec-stripped: yes
        harden-referral-path: yes

        hide-identity: yes
        hide-version: yes

        # Uncomment to enable qname minimisation.
        # https://tools.ietf.org/html/draft-ietf-dnsop-qname-minimisation-08
        #
        # qname-minimisation: yes

        # Uncomment to enable DNSSEC validation.
        #
        auto-trust-anchor-file: "/var/unbound/db/root.key"

        prefetch: yes

        # Serve zones authoritatively from Unbound to resolver clients.
        # Not for external service.
        #
        #local-zone: "local." static
        #local-data: "mycomputer.local. IN A 192.0.2.51"
        #local-zone: "2.0.192.in-addr.arpa." static
        #local-data-ptr: "192.0.2.51 mycomputer.local"

        # UDP EDNS reassembly buffer advertised to peers. Default 4096.
        # May need lowering on broken networks with fragmentation/MTU issues,
        # particularly if validating DNSSEC.
        #
        #edns-buffer-size: 1480

        # Use TCP for "forward-zone" requests. Useful if you are making
        # DNS requests over an SSH port forwarding.
        #
        #tcp-upstream: yes

        # DNS64 options, synthesizes AAAA records for hosts that don't have
        # them. For use with NAT64 (PF "af-to").
        #
        #module-config: "dns64 validator iterator"
        #dns64-prefix: 64:ff9b::/96     # well-known prefix (default)
        #dns64-synthall: no

remote-control:
        control-enable: yes
        control-use-cert: no
        control-interface: /var/run/unbound.sock

# Use an upstream forwarder (recursive resolver) for specific zones.
# Example addresses given below are public resolvers valid as of 2014/03.
#
#forward-zone:
#       name: "."                               # use for ALL queries
#       forward-addr: 74.82.42.42               # he.net
#       forward-addr: 2001:470:20::2            # he.net v6
#       forward-addr: 8.8.8.8                   # google.com
#       forward-addr: 2001:4860:4860::8888      # google.com v6
#       forward-addr: 208.67.222.222            # opendns.com
#       forward-first: yes                      # try direct if forwarder fails
#
```

> nano /etc/weekly.local

```
# Permet de faire la vérification DNSSEC
unbound-anchor -a "/var/unbound/db/root.key"
```

> sh /etc/weekly.local

> rcctl enable unbound

> rcctl start unbound

> nano /etc/resolv.conf

```
nameserver 127.0.0.1
```

Documentation : [http://man.openbsd.org/unbound.conf](http://man.openbsd.org/unbound.conf)

Documentation : [https://www.unbound.net/documentation/unbound.conf.html](https://www.unbound.net/documentation/unbound.conf.html)

Documentation : [http://obsd4a.net/wiki/doku.php?id=network:config:unbound_dnssec](http://obsd4a.net/wiki/doku.php?id=network:config:unbound_dnssec)

Documentation : [https://calomel.org/unbound_dns.html](https://calomel.org/unbound_dns.html)

Documentation : [https://homeserver-diy.net/wiki/index.php?title=Installer_et_configurer_son_serveur_DNS_connect%C3%A9_aux_serveurs_root_avec_Unbound](https://homeserver-diy.net/wiki/index.php?title=Installer_et_configurer_son_serveur_DNS_connect%C3%A9_aux_serveurs_root_avec_Unbound)