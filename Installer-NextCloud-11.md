# 8. Installer NextCloud

Pour fonctionner, NextCloud a besoin de certaines dépendances PHP. Nous allons donc procéder à leur installation.

> pkg_add -i php-zip-7.0.8p0 php-gd-7.0.8p0 php-curl-7.0.8p0

```
# pkg_add -i php-zip-7.0.8p0 php-gd-7.0.8p0 php-curl-7.0.8p0
quirks-2.241 signed on 2016-07-26T16:56:10Z
php-zip-7.0.8p0: ok
php-gd-7.0.8p0:png-1.6.23: ok
php-gd-7.0.8p0:jpeg-1.5.0p0v0: ok
Can't install php-gd-7.0.8p0 because of libraries
|library X11.16.1 not found
| not found anywhere
|library Xpm.9.0 not found
| not found anywhere
|library freetype.25.0 not found
| not found anywhere
Direct dependencies for php-gd-7.0.8p0 resolve to png-1.6.23 php-7.0.8p0 jpeg-1.5.0p0v0
Full dependency tree is jpeg-1.5.0p0v0 femail-1.0p1 libxml-2.9.3 php-7.0.8p0 xz-5.2.2p0 femail-chroot-1.0p2 gettext-0.19.7 png-1.6.23 libiconv-1.14p3
php-curl-7.0.8p0:nghttp2-1.12.0: ok
php-curl-7.0.8p0:curl-7.49.0: ok
php-curl-7.0.8p0: ok
```

Nous activons ensuite ces extensions.

> cp /etc/php-7.0.sample/* /etc/php-7.0/

Voici le résultat de cette copie.

> ls -l /etc/php-7.0/

```
# ls -l /etc/php-7.0/
total 12
-rw-r--r--  1 root  wheel  18 Mar 26 19:29 curl.ini
-rw-r--r--  1 root  wheel  26 Mar 26 19:29 opcache.ini
-rw-r--r--  1 root  wheel  17 Mar 26 19:29 zip.ini
```

Puis nous redémarrons le service PHP.

> rcctl restart php70_fpm

```
# rcctl restart php70_fpm
php70_fpm(ok)
php70_fpm(ok)
```

