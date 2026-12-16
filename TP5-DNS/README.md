# Rapport TP – Mise en place d'un serveur DNS avec BIND9

**Karol Birane Fall – L3 GLSI – 15 décembre 2026**

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés – Chapitre DNS |
| **Enseignant** | Dr. GUEYE |
| **Étudiant** | Karol Birane Fall |
| **Année** | 2026-2027 |

---

## Présentation

Un serveur DNS **BIND9** a été installé et configuré pour le domaine `polytech.local`. Il résout les noms internes (enregistrements A, CNAME, MX), fait la résolution inverse (PTR), et relaie les noms extérieurs vers des résolveurs publics, avec mise en cache. Tous les tests `dig` du cours ont été réalisés avec succès, depuis le serveur lui-même puis depuis une seconde machine.

## Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur DNS (`ns1`) | VM Ubuntu 26.04.1 LTS `karolfall`, **192.168.64.18** |
| Client supplémentaire | MacBook Air (machine hôte), **192.168.64.1** |
| Logiciel | BIND 9.20.24 (`named`) |
| Réseau | `192.168.64.0/24` |

### Adaptation du plan d'adressage

Le cours utilise le réseau `192.168.1.0/24`. Le plan a été transposé sur le réseau de la VM, en gardant les mêmes noms et les mêmes derniers octets :

| Nom | Cours | Réalisation |
|---|---|---|
| `ns1` (serveur DNS) | 192.168.1.9 | **192.168.64.18** (la VM) |
| `www` | 192.168.1.8 | 192.168.64.8 |
| `mail` | 192.168.1.7 | 192.168.64.7 |
| `client1` | 192.168.1.7 | **192.168.64.1** (le Mac, vrai client du réseau) |
| Zone inverse | `1.168.192.in-addr.arpa` | `64.168.192.in-addr.arpa` |

---

## 1. Installation de BIND9

```bash
sudo apt update
sudo apt install bind9 bind9-utils bind9-doc bind9-dnsutils -y
```

Le paquet `bind9utils` du cours s'appelle désormais `bind9-utils` ; `bind9-dnsutils` fournit la commande `dig`.

![Figure 1 – Installation de BIND9](images/figure-1.png)

*Figure 1 – Installation de BIND9*

```bash
systemctl status named --no-pager
sudo ss -tulnp | grep :53
```

Le service `named` est actif et écoute sur le **port 53** en UDP et en TCP.

![Figure 2 – Service named actif et à l'écoute sur le port 53](images/figure-2.png)

*Figure 2 – Service named actif et à l'écoute sur le port 53*

## 2. Options du serveur (`named.conf.options`)

Après sauvegarde du fichier d'origine (`named.conf.options.bak`) :

```
options {
    directory "/var/cache/bind";

    listen-on { 127.0.0.1; 192.168.64.18; };
    allow-query { localhost; 192.168.64.0/24; };

    recursion yes;
    allow-recursion { localhost; 192.168.64.0/24; };

    forwarders { 8.8.8.8; 1.1.1.1; };

    dnssec-validation auto;
};
```

| Directive | Rôle |
|---|---|
| `listen-on` | Adresses sur lesquelles BIND écoute : la machine et l'IP de la VM |
| `allow-query` | Machines autorisées à interroger le serveur |
| `recursion` / `allow-recursion` | Le serveur résout les noms extérieurs, mais **uniquement pour le réseau local** : sinon il deviendrait un résolveur ouvert, exploitable pour des attaques |
| `forwarders` | Les noms inconnus sont demandés à 8.8.8.8 et 1.1.1.1 |
| `dnssec-validation auto` | Vérification des signatures DNSSEC des réponses extérieures |

`sudo named-checkconf` ne renvoie rien : la syntaxe est correcte.

![Figure 3 – Options du serveur et vérification de la syntaxe](images/figure-3.png)

*Figure 3 – Options du serveur et vérification de la syntaxe*

## 3. Déclaration des zones (`named.conf.local`)

```bash
sudo mkdir -p /etc/bind/zones
```

```
zone "polytech.local" {
    type master;
    file "/etc/bind/zones/db.polytech.local";
};

zone "64.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.64";
};
```

La zone **directe** associe les noms aux adresses ; la zone **inverse** associe les adresses aux noms. Son nom reprend les octets du réseau **à l'envers** (`192.168.64` → `64.168.192`). `type master` fait de ce serveur la source officielle des deux zones.

![Figure 4 – Déclaration des zones](images/figure-4.png)

*Figure 4 – Déclaration des zones*

## 4. Fichier de zone directe

`/etc/bind/zones/db.polytech.local` :

```
$TTL    604800
@   IN  SOA ns1.polytech.local. admin.polytech.local. (
            2026121501  ; Serial (AAAAMMJJNN)
            604800      ; Refresh
            86400       ; Retry
            2419200     ; Expire
            604800 )    ; Negative Cache TTL

; Serveur de noms
@       IN  NS      ns1.polytech.local.

; Enregistrements A
ns1     IN  A       192.168.64.18
www     IN  A       192.168.64.8
mail    IN  A       192.168.64.7
client1 IN  A       192.168.64.1

; Alias
web     IN  CNAME   www

; Serveur de messagerie
@       IN  MX  10  mail.polytech.local.
```

| Élément | Signification |
|---|---|
| `$TTL` | Durée de conservation des réponses en cache (604 800 s = 7 jours) |
| `@` | La zone elle-même (`polytech.local`) |
| `SOA` | Identité de la zone : serveur primaire, responsable (`admin.polytech.local.` = `admin@polytech.local`), numéro de série et délais |
| `Serial` | Format AAAAMMJJNN, **à incrémenter à chaque modification** |
| `NS` | Serveur de noms de la zone |
| `A` | Nom → adresse IPv4 |
| `CNAME` | Alias : `web` renvoie vers `www` |
| `MX 10` | Serveur de messagerie du domaine, avec sa priorité |

```bash
sudo named-checkzone polytech.local /etc/bind/zones/db.polytech.local
```

Résultat : `zone polytech.local/IN: loaded serial 2026121501` puis `OK`.

![Figure 5 – Zone directe et vérification](images/figure-5.png)

*Figure 5 – Zone directe et vérification*

## 5. Fichier de zone inverse

Le cours ne détaillant pas ce fichier, il a été écrit sur le même modèle. `/etc/bind/zones/db.192.168.64` :

```
$TTL    604800
@   IN  SOA ns1.polytech.local. admin.polytech.local. (
            2026121501  ; Serial (AAAAMMJJNN)
            604800      ; Refresh
            86400       ; Retry
            2419200     ; Expire
            604800 )    ; Negative Cache TTL

; Serveur de noms
@       IN  NS      ns1.polytech.local.

; Enregistrements PTR (dernier octet -> nom complet)
18      IN  PTR     ns1.polytech.local.
8       IN  PTR     www.polytech.local.
7       IN  PTR     mail.polytech.local.
1       IN  PTR     client1.polytech.local.
```

Seul le dernier octet de l'adresse est écrit (la zone couvre déjà `192.168.64`), tandis que les noms sont complets, avec leur point final.

```bash
sudo named-checkzone 64.168.192.in-addr.arpa /etc/bind/zones/db.192.168.64
```

![Figure 6 – Zone inverse et vérification](images/figure-6.png)

*Figure 6 – Zone inverse et vérification*

### Erreur provoquée volontairement

Comme le suggère le cours, le point final du nom du serveur de noms a été retiré, sur une **copie** du fichier :

```bash
sed 's/NS      ns1.polytech.local./NS      ns1.polytech.local/' /etc/bind/zones/db.polytech.local > /tmp/db.erreur
named-checkzone polytech.local /tmp/db.erreur
```

Sans le point final, BIND complète le nom avec celui de la zone : le serveur de noms devient `ns1.polytech.local.polytech.local`, qui n'existe pas. La zone est refusée : `has no address records (A or AAAA)` puis `not loaded due to errors`. D'où l'importance de vérifier chaque zone avant de redémarrer.

![Figure 7 – Zone refusée à cause d'un point final manquant](images/figure-7.png)

*Figure 7 – Zone refusée à cause d'un point final manquant*

## 6. Application de la configuration

```bash
sudo systemctl restart named
systemctl status named --no-pager
sudo journalctl -u named -n 20 --no-pager
```

Le service redémarre et reste actif ; le journal indique le chargement des deux zones avec le numéro de série `2026121501`.

![Figure 8 – Redémarrage de named](images/figure-8.png)

*Figure 8 – Redémarrage de named*

## 7. Configuration du client

Le cours modifie directement `/etc/resolv.conf`. Sur Ubuntu, ce fichier est **généré par systemd-resolved** (son en-tête indique « Do not edit ») et serait écrasé. La configuration a donc été faite dans systemd-resolved :

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/polytech.conf > /dev/null <<'EOF'
[Resolve]
DNS=192.168.64.18
Domains=polytech.local
EOF
sudo systemctl restart systemd-resolved
```

| Paramètre | Équivalent dans `/etc/resolv.conf` (cours) |
|---|---|
| `DNS=192.168.64.18` | `nameserver 192.168.1.9` |
| `Domains=polytech.local` | `search polytech.local` |

Un premier essai avec `Domains=polytech.local ~polytech.local` n'a pas ajouté le domaine de recherche : la forme `~` ne sert qu'à l'aiguillage des requêtes, et elle a pris le dessus.

![Figure 9 – Premier essai : domaine de recherche absent](images/figure-9.png)

*Figure 9 – Premier essai : domaine de recherche absent*

Avec `Domains=polytech.local` seul, le serveur DNS et le domaine de recherche sont pris en compte (`search polytech.local` dans `/etc/resolv.conf`).

![Figure 10 – Client configuré](images/figure-10.png)

*Figure 10 – Client configuré*

---

## 8. Tests de résolution avec dig

Les requêtes sont envoyées directement au serveur (`@192.168.64.18`). Dans chaque réponse, on repère : le **statut** (`NOERROR` ou `NXDOMAIN`), le drapeau **`aa`** (*authoritative answer* : réponse du serveur responsable de la zone), la **section ANSWER** et le **temps de réponse**.

L'avertissement `.local is reserved for Multicast DNS` apparaît aussi dans le cours : le suffixe `.local` est normalement réservé à mDNS (Bonjour, Avahi), mais il fonctionne ici puisque la requête est adressée explicitement au serveur BIND.

### Enregistrement A

```bash
dig @192.168.64.18 www.polytech.local
```

`status: NOERROR`, drapeau `aa`, réponse `www.polytech.local. 604800 IN A 192.168.64.8` en 2 ms.

![Figure 11 – Résolution de www.polytech.local](images/figure-11.png)

*Figure 11 – Résolution de www.polytech.local*

### Alias CNAME

```bash
dig @192.168.64.18 web.polytech.local
```

Deux réponses : `web` est un alias de `www.polytech.local.`, qui pointe vers `192.168.64.8`. Le serveur suit l'alias et renvoie directement l'adresse finale.

![Figure 12 – Résolution de l'alias web](images/figure-12.png)

*Figure 12 – Résolution de l'alias web*

### Serveur de messagerie MX

```bash
dig @192.168.64.18 MX polytech.local
```

Réponse `MX 10 mail.polytech.local.`, et dans la section ADDITIONAL l'adresse de `mail` (`192.168.64.7`), fournie d'avance pour éviter une seconde requête.

![Figure 13 – Enregistrement MX](images/figure-13.png)

*Figure 13 – Enregistrement MX*

### Nom extérieur et effet du cache

```bash
dig @192.168.64.18 google.com   # lancé deux fois
```

| | 1re requête | 2e requête |
|---|---|---|
| Temps de réponse | **31 ms** | **1 ms** |
| TTL | 177 s | 96 s |
| Drapeau `aa` | Absent | Absent |

Le drapeau `aa` est absent : le serveur n'est pas responsable de `google.com` et a obtenu la réponse auprès de ses *forwarders*. La 2e requête est servie depuis le **cache** : 31 fois plus rapide, avec un TTL qui a diminué du temps écoulé entre les deux requêtes.

![Figure 14 – Résolution de google.com et effet du cache](images/figure-14.png)

*Figure 14 – Résolution de google.com et effet du cache*

### Résolution inverse PTR

```bash
dig @192.168.64.18 -x 192.168.64.8
```

La question porte sur `8.64.168.192.in-addr.arpa` et la réponse est `PTR www.polytech.local.`, avec le drapeau `aa`.

![Figure 15 – Résolution inverse de 192.168.64.8](images/figure-15.png)

*Figure 15 – Résolution inverse de 192.168.64.8*

### Résolution par le système

```bash
ping -c 1 www
```

Le nom court `www` est complété en `www.polytech.local` grâce au domaine de recherche, puis résolu en `192.168.64.8`. Le ping échoue car cette machine n'existe pas réellement, mais la résolution du nom est prouvée.

![Figure 16 – Résolution du nom court par le système](images/figure-16.png)

*Figure 16 – Résolution du nom court par le système*

### Test depuis une autre machine (le Mac)

Le port DNS a été ouvert dans le pare-feu de la VM pour le réseau local :

```bash
sudo ufw allow from 192.168.64.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.64.0/24 to any port 53 proto tcp
```

Depuis le Terminal du Mac :

```bash
dig @192.168.64.18 www.polytech.local +short
dig @192.168.64.18 -x 192.168.64.1 +short
```

Le Mac obtient `192.168.64.8` pour `www`, et le serveur l'identifie lui-même comme `client1.polytech.local.` à partir de son adresse.

![Figure 17 – Requêtes envoyées depuis le Mac](images/figure-17.png)

*Figure 17 – Requêtes envoyées depuis le Mac*

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Paquet `bind9utils` introuvable | Renommé dans les versions récentes d'Ubuntu | Paquet `bind9-utils` (+ `bind9-dnsutils` pour `dig`) |
| `/etc/resolv.conf` non modifiable durablement | Fichier généré par systemd-resolved | Configuration dans `/etc/systemd/resolved.conf.d/polytech.conf` |
| Domaine de recherche absent | `~polytech.local` (aiguillage seul) avait pris le dessus | `Domains=polytech.local` sans `~` |
| Avertissement `.local is reserved for Multicast DNS` | `.local` est réservé à mDNS | Sans conséquence avec une requête adressée au serveur ; un domaine comme `polytech.lan` l'éviterait |
| Messages `network unreachable resolving … 2001:…` au premier démarrage | La VM n'a pas d'IPv6, BIND tente quand même les serveurs racine en IPv6 | Sans conséquence ; les requêtes passent en IPv4 |
| Mac sans réponse à prévoir | Pare-feu `ufw` actif depuis le TP RDP | Ouverture du port 53 pour `192.168.64.0/24` uniquement |

## Conclusion

Ce TP montre le fonctionnement complet d'un serveur DNS faisant autorité pour un domaine interne : déclaration des zones, enregistrements A, CNAME, MX et PTR, puis vérification systématique avec `named-checkconf` et `named-checkzone` avant tout redémarrage. Le serveur joue aussi le rôle de résolveur récursif pour le réseau local, limité à ce réseau pour ne pas devenir un résolveur ouvert, et le test sur `google.com` met en évidence l'intérêt du cache : la seconde réponse est 31 fois plus rapide.
