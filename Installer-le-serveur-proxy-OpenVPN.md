# Installer le serveur proxy OpenVPN

> pkg_add openvpn

```
# pkg_add openvpn
quirks-2.241 signed on 2016-07-26T16:56:10Z
openvpn-2.3.11: ok
Look in /usr/local/share/doc/pkg-readmes for extra documentation.
```

> pkg_add openvpn_bsdauth

```
# pkg_add openvpn_bsdauth
quirks-2.241 signed on 2016-07-26T16:56:10Z
openvpn_bsdauth-7p0: ok
```

> pkg_add easy-rsa

```
# pkg_add easy-rsa
quirks-2.241 signed on 2016-07-26T16:56:10Z
easy-rsa-3.0.1:openssl-1.0.2h: ok
easy-rsa-3.0.1: ok
--- +openssl-1.0.2h -------------------
You may wish to add /usr/local/lib/eopenssl/man to /etc/man.conf
```

> install -m 700 -d /etc/openvpn/private

> install -m 755 -d /etc/openvpn/certs

> install -m 755 -d /var/log/openvpn

> mkdir -p /tmp/openvpn

> cd /tmp/openvpn

> cp -r /usr/local/share/easy-rsa/* .

> cp vars.example vars

```
set_var EASYRSA_REQ_COUNTRY     "FR"
set_var EASYRSA_REQ_PROVINCE    "France"
set_var EASYRSA_REQ_CITY        "VotreVille"
set_var EASYRSA_REQ_ORG         "VotreEntreprise"
set_var EASYRSA_REQ_EMAIL       "user@mail.com"
set_var EASYRSA_REQ_OU          "VotreUniteOrganisation"

set_var EASYRSA_KEY_SIZE        4096
```

> ./easyrsa init-pki

```
# ./easyrsa init-pki

Note: using Easy-RSA configuration from: ./vars

init-pki complete; you may now create a CA or requests.
Your newly created PKI dir is: /tmp/openvpn/pki
```

> ./easyrsa build-ca nopass

```
# ./easyrsa build-ca nopass

Note: using Easy-RSA configuration from: ./vars
Generating a 4096 bit RSA private key
..............................................++
..............................................++
writing new private key to '/tmp/openvpn/pki/private/ca.key.oE68eY7HMa'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [Easy-RSA CA]:dodoritfort.xyz

CA creation complete and you may now import and sign cert requests.
Your new CA certificate file for publishing is at:
/tmp/openvpn/pki/ca.crt
```

> ./easyrsa build-server-full server nopass

```
# ./easyrsa build-server-full server nopass

Note: using Easy-RSA configuration from: ./vars
Generating a 4096 bit RSA private key
.......................................++
.......................................++
writing new private key to '/tmp/openvpn/pki/private/server.key.lcDSxZJnN3'
-----
Using configuration from /tmp/openvpn/openssl-1.0.cnf
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'server'
Certificate is to be certified until Mar 23 16:36:37 2027 GMT (3650 days)

Write out database with 1 new entries
Data Base Updated
```

> ./easyrsa gen-dh

```
# ./easyrsa gen-dh

Note: using Easy-RSA configuration from: ./vars
Generating DH parameters, 4096 bit long safe prime, generator 2
This is going to take a long time
.............................................................
DH parameters of size 4096 created at /tmp/openvpn/pki/dh.pem
```

> ./easyrsa gen-crl

```
# ./easyrsa gen-crl

Note: using Easy-RSA configuration from: ./vars
Using configuration from /tmp/openvpn/openssl-1.0.cnf

An updated CRL has been created.
CRL file: /tmp/openvpn/pki/crl.pem
```

> chown -R _openvpn:wheel pki/*

> chmod -R 600 pki/*

> cd /etc/openvpn

> cp -p /tmp/openvpn/pki/ca.crt certs/ca.crt

> cp -p /tmp/openvpn/pki/issued/server.crt certs/server.crt

> cp -p /tmp/openvpn/pki/private/server.key private/server.key

> cp -p /tmp/openvpn/pki/dh.pem dh.pem

> cp -p /tmp/openvpn/pki/crl.pem crl.pem

> rm -rf /tmp/openvpn