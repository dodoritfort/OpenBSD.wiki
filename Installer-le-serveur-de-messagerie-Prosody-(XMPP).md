# Installer le serveur de messagerie Prosody (XMPP)

Prosody est un serveur de messagerie instantanée XMPP écrit en LUA. Ses objectifs sont d'être simple à configurer, d'être modulaire et de consommer peu de ressource système.

## 1. Installation

Rien de plus simple pour l'installer ! Il suffit d'exécuter la commande suivante.

> pkg_add prosody

## 2. Configuration minimale

Une fois l'installation effectuée, il faut éditer le fichier de configuration `prosody.cfg.lua`.

A savoir que le double-tiret `--` sert à commenter les lignes.

> nano /etc/prosody/prosody.cfg.lua

```
-- VirtualHost "localhost"
VirtualHost "votredomaine.fr"
```

## 3. Premier démarrage

Après avoir configuré notre domaine, nous pouvons dès à présent démarrer notre serveur prosody.

> rcctl start prosody

Nous vérifions ensuite que le service est bien démarré.

> prosodyctl status

```
# prosodyctl status
Prosody is running with PID 99255
```

Pour qu'il soit exécuté à chaque démarrage, nous devons l'activer.

> rcctl enable prosody

Documentation : https://prosody.im/doc/prosodyctl

## 4. Ajouter un utilisateur

Par défaut, l'option de création de compte via un client XMPP est désactivée. Il s'agit de la ligne `allow_registration = false;` du fichier de configuration.

Nous devons donc le créer manuellement via la commande suivante où `votredomaine.fr` est celui que nous avons spécifié dans le `VirtualHost` du fichier de configuration.

> prosodyctl adduser user@votredomaine.fr

Nous pouvons ensuite nous connecter avec le client XMPP de notre choix et vérifier le fichier log.

> cat /var/prosody/prosody.log

```
# cat /var/prosody/prosody.log
Mar 25 11:48:13 general info    Hello and welcome to Prosody version 0.9.10
Mar 25 11:48:13 general info    Prosody is using the select backend for connection handling
Mar 25 11:48:13 portmanager     info    Activated service 'c2s' on [::]:5222, [*]:5222
Mar 25 11:48:13 portmanager     info    Activated service 'legacy_ssl' on no ports
Mar 25 11:48:13 portmanager     info    Activated service 's2s' on [::]:5269, [*]:5269
Mar 25 11:48:13 mod_posix       info    Prosody is about to detach from the console, disabling further console output
Mar 25 11:48:13 mod_posix       info    Successfully daemonized to PID 5826
Mar 25 11:49:16 c2s107ce75ddf80 info    Client connected
Mar 25 11:49:20 c2s107ce75ddf80 info    Authenticated as user@votredomaine.fr
Mar 25 11:49:37 c2s107ce75ddf80 info    Client disconnected: closed
```

Pour changer le mot de passe d'un utilisateur.

> prosodyctl passwd user@votredomaine.fr

Pour supprimer un utilisateur.

> prosodyctl deluser user@dodoritfort.xyz

Documentation : http://prosody.im/doc/creating_accounts