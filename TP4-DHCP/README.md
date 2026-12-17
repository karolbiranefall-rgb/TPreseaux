# Rapport TP – Déploiement d'un serveur DHCP Kea

**Karol Birane Fall – L3 GLSI – 11 décembre 2026**

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés – Partie II, chapitre 1 |
| **Enseignant** | Dr. GUEYE |
| **Étudiant** | Karol Birane Fall |
| **Année** | 2026-2027 |

---

## Présentation

Les cinq manipulations du TP ont été réalisées avec succès. Un serveur **Kea DHCP** distribue des adresses sur un sous-réseau `192.168.10.0/24`, attribue toujours la même adresse au poste réservé, enregistre ses baux dans une base **MySQL (MariaDB)**, et répond aux requêtes de l'**API REST** de `kea-ctrl-agent`.

**Point de vérification du cours atteint :** le client réservé reçoit `192.168.10.50` à chaque demande, et la commande `lease4-get-all` envoyée à `kea-ctrl-agent` renvoie ce bail depuis la base de données.

## Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur | VM Ubuntu 26.04.1 LTS (`karolfall`, ARM64, sous UTM sur macOS) |
| Kea | **3.0.3** (le cours utilise la 2.4.1) |
| Base de données | MariaDB 11.8.6 (compatible avec le backend MySQL de Kea) |
| Réseau du TP | Réseau virtuel isolé `192.168.10.0/24`, créé dans la VM |

### Pourquoi un réseau de TP isolé

Un serveur DHCP répond à toutes les demandes du réseau sur lequel il est branché. Le lancer sur le réseau habituel de la VM l'aurait mis en concurrence avec le DHCP du Mac hôte, qui attribue déjà l'adresse `192.168.64.18` à la VM, au risque de perturber ce réseau.

Le TP a donc été réalisé sur un **réseau virtuel entièrement interne à la VM**, construit avec les outils réseau de Linux :

- un **commutateur virtuel** `br-lab` (bridge), d'adresse `192.168.10.1`, sur lequel Kea écoute ;
- deux **postes clients** simulés par des *namespaces* réseau : chacun possède sa propre carte réseau, sa propre adresse MAC et sa propre pile réseau, comme une machine indépendante.

```
  Serveur Kea                                     Postes clients (namespaces)
  ┌──────────────────────┐   câbles virtuels   ┌──────────────────────────────────┐
  │ br-lab 192.168.10.1  │═════════════════════│ client1 : MAC 08:00:27:aa:bb:cc  │ → réservé : 192.168.10.50
  │ Kea écoute ici       │═════════════════════│ client2 : MAC 2e:cf:e6:f9:e0:ec  │ → pool : 192.168.10.100
  └──────────────────────┘                     └──────────────────────────────────┘
```

Le plan d'adressage est exactement celui du cours : sous-réseau `192.168.10.0/24`, passerelle `.1`, pool `.100` à `.200`, réservation `08:00:27:aa:bb:cc → 192.168.10.50`.

### Différences avec le cours

| Cours | Réalisation | Raison |
|---|---|---|
| Interface `enp0s3` | Interface `br-lab` | Réseau de TP isolé (voir ci-dessus) |
| Kea 2.4.1, backend MySQL intégré | Kea 3.0.3, backend MySQL chargé comme module (`libdhcp_mysql.so`) | Depuis Kea 3.0, les backends de base de données sont des *hooks* |
| `sudo kea-dhcp4 -t …` | `sudo -u _kea kea-dhcp4 -t …` | AppArmor bloque Kea lancé en root (voir Difficultés) |
| `mysql-server` | MariaDB, déjà installé | Compatible avec le backend MySQL de Kea ; évite un conflit de paquets |
| `"host": "localhost"` | `"host": "127.0.0.1"` | AppArmor interdit à Kea le socket local de la base (voir Difficultés) |
| `curl` sans authentification | `curl -u kea-api:…` | L'API de Kea est protégée par mot de passe sur Ubuntu |
| Filtre Wireshark `bootp` | Filtre `dhcp` | Nouveau nom du filtre dans les versions récentes de Wireshark |
| Postes clients physiques ou VM | Postes clients simulés (namespaces) | Un seul ordinateur Linux disponible |

---

## Manipulation 1 – Installation de Kea, sous-réseau, pool et réservation

### Installation et vérification

```bash
sudo apt update
sudo apt install kea-dhcp4-server -y
kea-dhcp4 -V
systemctl status kea-dhcp4-server --no-pager
```

Kea **3.0.3** est installé et le service est actif. Seul le backend **Memfile** est listé : avec Kea 3.0, MySQL s'ajoute comme module (manipulation 5). L'avertissement `DHCPSRV_NO_SOCKETS_OPEN no interface configured` est normal à ce stade : la configuration par défaut n'écoute sur aucune interface.

![Figure 1 – Version de Kea et état du service](images/figure-1.png)

*Figure 1 – Version de Kea et état du service*

### Création du réseau de TP

Le réseau virtuel est décrit dans un script, car il disparaît à chaque redémarrage de la VM :

```bash
#!/bin/bash
# Reseau de TP DHCP : un switch virtuel (br-lab) et deux postes clients
ip link add br-lab type bridge
ip addr add 192.168.10.1/24 dev br-lab
ip link set br-lab up
for i in 1 2; do
  ip netns add client$i
  ip link add veth-c$i type veth peer name eth0 netns client$i
  ip link set veth-c$i master br-lab
  ip link set veth-c$i up
  ip netns exec client$i ip link set lo up
done
ip netns exec client1 ip link set eth0 address 08:00:27:aa:bb:cc
ip netns exec client1 ip link set eth0 up
ip netns exec client2 ip link set eth0 up
```

Le pare-feu `ufw` étant actif sur la VM, le port DHCP du serveur est ouvert sur ce réseau :

```bash
sudo ufw allow in on br-lab to any port 67 proto udp
```

Résultat : `br-lab` est actif avec l'adresse `192.168.10.1/24`, client1 porte la MAC réservée `08:00:27:aa:bb:cc`, et les deux clients n'ont pas encore d'adresse IP.

![Figure 2 – Création du réseau de TP et des deux postes clients](images/figure-2.png)

*Figure 2 – Création du réseau de TP et des deux postes clients*

### Configuration JSON

Après sauvegarde du fichier d'origine (`sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak`), la configuration du cours est appliquée, avec l'interface `br-lab` et la réservation placée dans le sous-réseau :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "br-lab" ] },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:aa:bb:cc",
            "ip-address": "192.168.10.50",
            "hostname": "serveur-impression"
          }
        ]
      }
    ]
  }
}
```

| Paramètre | Rôle |
|---|---|
| `valid-lifetime` 3600 | Durée du bail : 1 heure |
| `renew-timer` 900 / `rebind-timer` 1800 | Le client renouvelle son bail après 15 min (T1), puis contacte n'importe quel serveur après 30 min (T2) |
| `authoritative` | Le serveur refuse (DHCPNAK) les demandes d'adresses qui ne correspondent pas à son sous-réseau |
| `option-data` | Passerelle, serveurs DNS et nom de domaine transmis aux clients |
| `reservations` | La MAC `08:00:27:aa:bb:cc` reçoit toujours `192.168.10.50`, en dehors du pool |

---

## Manipulation 2 – Validation de la syntaxe et redémarrage

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

La validation ne renvoie aucune erreur et confirme la ligne `DHCPSRV_CFGMGR_ADD_IFACE listening on interface br-lab`. Les deux avertissements `DHCPSRV_MT_DISABLED_QUEUE_CONTROL` et `DHCP4_RESERVATIONS_LOOKUP_FIRST_ENABLED` sont normaux : Kea 3.0 fonctionne en multi-threading par défaut et adapte deux réglages en conséquence. Le service redémarre et reste actif.

Le test doit être lancé sous le compte du service, `_kea`, et non directement avec `sudo` (voir Difficultés).

---

## Manipulation 3 – Observation du cycle DORA avec Wireshark

Outils installés : Wireshark, `tcpdump` (enregistrement) et BusyBox (client DHCP `udhcpc`).

```bash
sudo DEBIAN_FRONTEND=noninteractive apt install wireshark tcpdump busybox -y
```

![Figure 3 – Outils installés](images/figure-3.png)

*Figure 3 – Outils installés*

Les échanges DHCP sont enregistrés sur `br-lab` pendant que les deux clients demandent une adresse. Le client `udhcpc` est lancé avec `-s /bin/true` pour obtenir un bail sans modifier la configuration de la VM.

```bash
# Terminal 1 : enregistrement
sudo tcpdump -i br-lab -n -w /tmp/dora.pcap udp port 67 or udp port 68

# Terminal 2 : demandes des deux clients
sudo ip netns exec client2 busybox udhcpc -i eth0 -f -q -n -s /bin/true
sudo ip netns exec client1 busybox udhcpc -i eth0 -f -q -n -s /bin/true
```

L'enregistrement contient **8 paquets** : 4 par client.

![Figure 4 – Enregistrement des échanges DHCP avec tcpdump](images/figure-4.png)

*Figure 4 – Enregistrement des échanges DHCP avec tcpdump*

Le fichier est ensuite ouvert dans Wireshark (`wireshark /tmp/dora.pcap`, filtre `dhcp`). On y retrouve deux fois le cycle complet :

| N° | Source → Destination | Message | Rôle |
|---|---|---|---|
| 1 / 5 | 0.0.0.0 → 255.255.255.255 | **Discover** | Le client, sans adresse, cherche un serveur DHCP en broadcast (port 68 → 67) |
| 2 / 6 | 192.168.10.1 → client | **Offer** | Le serveur propose une adresse : `.100` pour client2, `.50` pour client1 |
| 3 / 7 | 0.0.0.0 → 255.255.255.255 | **Request** | Le client demande l'adresse proposée, toujours en broadcast |
| 4 / 8 | 192.168.10.1 → client | **ACK** | Le serveur confirme et le bail commence |

![Figure 5 – Cycle DORA des deux clients dans Wireshark](images/figure-5.png)

*Figure 5 – Cycle DORA des deux clients dans Wireshark*

Côté clients, client2 obtient `192.168.10.100` (première adresse du pool) et client1 obtient `192.168.10.50` (adresse réservée), avec une durée de bail de 3600 s.

![Figure 6 – Baux obtenus par les deux clients](images/figure-6.png)

*Figure 6 – Baux obtenus par les deux clients*

---

## Manipulation 4 – Vérification de la réservation

Client1 demande puis **libère** son adresse trois fois de suite (option `-R` : *release*) :

```bash
for n in 1 2 3; do
  echo "--- Demande n°$n ---"
  sudo ip netns exec client1 busybox udhcpc -i eth0 -f -q -n -R -s /bin/true
done
sudo cat /var/lib/kea/kea-leases4.csv
```

À chaque demande, même après avoir rendu son bail, client1 reçoit **`192.168.10.50`**. Le fichier des baux (backend *memfile*) contient les deux baux, dont celui de `08:00:27:aa:bb:cc` avec le nom `serveur-impression`.

![Figure 7 – Trois demandes successives et fichier des baux](images/figure-7.png)

*Figure 7 – Trois demandes successives et fichier des baux*

---

## Manipulation 5 – Backend MySQL et API REST

### Vérification des paquets

```bash
apt-cache policy kea-admin kea-ctrl-agent
ls /usr/lib/$(uname -m)-linux-gnu/kea/hooks/
```

`kea-admin` est installé et `kea-ctrl-agent` disponible. Les modules nécessaires sont présents : `libdhcp_mysql.so` (backend MySQL), `libdhcp_lease_cmds.so` (commande `lease4-get-all`) et `libdhcp_host_cmds.so` (commande `reservation-add`, gratuite depuis Kea 3.0).

![Figure 8 – Paquets et modules Kea disponibles](images/figure-8.png)

*Figure 8 – Paquets et modules Kea disponibles*

### Création et initialisation de la base

```bash
sudo mariadb -e "CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY '<mot_de_passe_bdd>';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;"
sudo kea-admin db-init mysql -u kea -p <mot_de_passe_bdd> -n kea
```

`kea-admin` détecte MariaDB 11.8.6 et crée le schéma de Kea en **version 30.0** (19.0 dans le cours, avec Kea 2.4).

### Basculement de la configuration

Trois blocs sont ajoutés ou modifiés dans `/etc/kea/kea-dhcp4.conf` :

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "kea4-ctrl-socket"
},
"hooks-libraries": [
  { "library": "/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_mysql.so" },
  { "library": "/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" },
  { "library": "/usr/lib/aarch64-linux-gnu/kea/hooks/libdhcp_host_cmds.so" }
],
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "<mot_de_passe_bdd>",
  "host": "127.0.0.1",
  "port": 3306
}
```

- `hooks-libraries` charge le backend MySQL et les commandes de l'API ;
- `lease-database` remplace le bloc `memfile` par la base MySQL ;
- `control-socket` crée la prise `/run/kea/kea4-ctrl-socket` par laquelle `kea-ctrl-agent` transmet les commandes au serveur.

Après redémarrage, le journal confirme le chargement du module et la connexion : `MYSQL_LB_DB opening MySQL lease database: host=127.0.0.1 name=kea … type=mysql`.

![Figure 9 – Kea connecté à la base de données](images/figure-9.png)

*Figure 9 – Kea connecté à la base de données*

### Baux enregistrés dans la base

Les deux clients redemandent une adresse, puis la table `lease4` est interrogée directement :

```bash
sudo mariadb kea -e "SELECT INET_NTOA(address) AS adresse_ip, HEX(hwaddr) AS adresse_mac, valid_lifetime AS duree_s, expire FROM lease4;"
```

Les deux baux sont dans la base : `192.168.10.50` pour `080027AABBCC` et `192.168.10.100` pour client2. Le backend a bien basculé du fichier CSV vers la base de données.

![Figure 10 – Baux enregistrés dans la table lease4](images/figure-10.png)

*Figure 10 – Baux enregistrés dans la table lease4*

### API REST avec kea-ctrl-agent

```bash
sudo DEBIAN_FRONTEND=noninteractive apt install kea-ctrl-agent -y
```

Sur Ubuntu, l'agent écoute sur `127.0.0.1:8000` comme dans le cours, mais son API est protégée par une authentification *basic* (utilisateur `kea-api`, mot de passe lu dans `/etc/kea/kea-api-password`). Le fichier de mot de passe est créé avec des droits restreints, puis l'agent est démarré :

```bash
echo -n '<mot_de_passe_api>' | sudo tee /etc/kea/kea-api-password > /dev/null
sudo chown root:_kea /etc/kea/kea-api-password
sudo chmod 640 /etc/kea/kea-api-password
sudo systemctl enable --now kea-ctrl-agent
```

![Figure 11 – Mot de passe de l'API et démarrage de l'agent](images/figure-11.png)

*Figure 11 – Mot de passe de l'API et démarrage de l'agent*

**Liste des baux actifs (`lease4-get-all`) :**

```bash
curl -s -u kea-api:<mot_de_passe_api> -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000 | python3 -m json.tool
```

L'API répond `"result": 0` et `"2 IPv4 lease(s) found."`, dont le bail `192.168.10.50` de `08:00:27:aa:bb:cc` (`serveur-impression`), lu depuis la base MySQL. **C'est le point de vérification du TP.**

![Figure 12 – Baux actifs renvoyés par l'API REST](images/figure-12.png)

*Figure 12 – Baux actifs renvoyés par l'API REST*

**Configuration active (`config-get`) et réservation à chaud (`reservation-add`) :**

```bash
curl -s -u kea-api:<mot_de_passe_api> -X POST -H "Content-Type: application/json" \
  -d '{ "command": "config-get", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000 | python3 -m json.tool | head -n 25

curl -s -u kea-api:<mot_de_passe_api> -X POST -H "Content-Type: application/json" \
  -d '{ "command": "reservation-add", "service": ["dhcp4"], "arguments": { "reservation": { "subnet-id": 1, "hw-address": "08:00:27:11:22:33", "ip-address": "192.168.10.60" }, "operation-target": "memory" } }' \
  http://127.0.0.1:8000 | python3 -m json.tool
```

`config-get` renvoie la configuration en cours d'exécution, et `reservation-add` ajoute la réservation `08:00:27:11:22:33 → 192.168.10.60` **sans redémarrer le service** (`"result": 0`, `"Host added."`). Avec Kea 3.0, le paramètre `"operation-target": "memory"` précise que la réservation est enregistrée dans la configuration en mémoire, faute de base de données dédiée aux réservations.

![Figure 13 – Commandes config-get et reservation-add](images/figure-13.png)

*Figure 13 – Commandes config-get et reservation-add*

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Risque de conflit avec le DHCP existant | Le réseau de la VM est déjà servi par le DHCP du Mac hôte | Réseau de TP isolé dans la VM (bridge `br-lab` + clients en namespaces) |
| `sudo kea-dhcp4 -t` : « Unable to open file /etc/kea/kea-dhcp4.conf » | `/etc/kea` appartient au compte `_kea` (`drwxr-x---`) ; AppArmor interdit à Kea lancé en root d'outrepasser ces droits (`dac_override`, `dac_read_search` refusés) | Test lancé sous le compte du service : `sudo -u _kea kea-dhcp4 -t …` |
| Seul le backend Memfile est disponible | Kea 3.0 sépare les backends de base de données en modules | Chargement de `libdhcp_mysql.so` dans `hooks-libraries` |
| « Can't connect to local MySQL server through socket … (13) » | AppArmor interdit à Kea d'utiliser le socket local de MariaDB (`localhost`) | Connexion par TCP : `"host": "127.0.0.1"` |
| `kea-ctrl-agent` installé mais inactif | Sur Ubuntu, l'API exige un mot de passe et le fichier `kea-api-password` n'existait pas | Création du fichier de mot de passe et `curl -u kea-api:…` |
| `reservation-add` sans base de réservations | Kea 3.0 doit savoir où enregistrer la réservation | Paramètre `"operation-target": "memory"` |
| Filtre Wireshark `bootp` | Ancien nom du protocole dans Wireshark | Filtre `dhcp` |
| Réseau de TP perdu au redémarrage | Les bridges et namespaces ne sont pas persistants | Script `~/lab-dhcp.sh` à relancer, puis redémarrage de Kea |

## Conclusion

Ce TP confirme les apports de Kea par rapport à isc-dhcp-server : configuration en JSON validable avant redémarrage, réservations par adresse MAC, stockage des baux dans une base de données partageable, et pilotage à chaud par une API REST. Le protocole, lui, reste celui du DHCP classique : le cycle DORA sur UDP 67/68 observé dans Wireshark. Avec Kea 3.0 sur Ubuntu 26.04, la sécurité est renforcée (AppArmor, compte de service dédié, API protégée par mot de passe), ce qui demande quelques adaptations par rapport aux commandes du cours, sans changer les principes.
