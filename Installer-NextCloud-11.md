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

Problème ! Nous constatons que certaines librairies sont manquantes. Il s'agit des sets X qui n'ont pas été installé lors de l'installation du système d'exploitation. Pour résoudre ce problème se rendre sur [cette page](https://github.com/dodoritfort/OpenBSD/wiki/Installer-les-headers-X-manquants).

Une fois le set X installé, on peut retenter l'installation de php-gd.

> pkg_add -i php-gd-7.0.8p0

```
# pkg_add -i php-gd-7.0.8p0
quirks-2.241 signed on 2016-07-26T16:56:10Z
php-gd-7.0.8p0: ok
```

Parfait !

Nous activons ensuite ces extensions.

> cp /etc/php-7.0.sample/* /etc/php-7.0/

Voici le résultat de cette copie.

> ls -l /etc/php-7.0/

```
# ls -l /etc/php-7.0/
total 16
-rw-r--r--  1 root  wheel  18 Mar 26 19:53 curl.ini
-rw-r--r--  1 root  wheel  16 Mar 26 19:53 gd.ini
-rw-r--r--  1 root  wheel  26 Mar 26 19:53 opcache.ini
-rw-r--r--  1 root  wheel  17 Mar 26 19:53 zip.ini
```

Une chose importante avant de continuer mais surtout avant d'utiliser NextCloud... Il faut modifier le fichier de configuration PHP afin de lui signaler que nous voulons augmenter la taille maximale possible des fichiers en upload.

> nano /etc/php-7.0.ini

Puis nous modifions les lignes `post_max_size` et `upload_max_filesize` tel que ci-dessous afin d'augmenter ce volume à 5Go.

```
post_max_size = 5000M
upload_max_filesize = 5000M
```

Puis nous redémarrons le service PHP.

> rcctl restart php70_fpm

```
# rcctl restart php70_fpm
php70_fpm(ok)
php70_fpm(ok)
```

Rendons-nous ensuite à l'adresse de notre serveur pour la configuration de NextCloud.

`http://cloud.votredomaine.fr/`