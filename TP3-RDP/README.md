# Rapport TP – Configuration et utilisation de Remote Desktop Protocol (RDP)

**Karol Birane Fall – L3 GLSI – 5 décembre 2026**

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés |
| **Enseignant** | Dr. GUEYE |
| **Étudiant** | Karol Birane Fall |
| **Année** | 2026-2027 |

---

> **Note à l'attention de Dr. GUEYE**
>
> Le sujet demande une machine Windows (Pro, Enterprise ou Education) comme serveur RDP. Je ne dispose que d'ordinateurs Mac et d'une machine virtuelle Ubuntu : je n'ai accès à aucune machine Windows, et macOS ne peut pas jouer le rôle de serveur RDP.
>
> J'ai donc réalisé le TP en remplaçant le serveur Windows par le serveur RDP intégré à Ubuntu (GNOME Remote Desktop), et en reproduisant chaque étape du sujet avec son équivalent. Le client Windows « Connexion Bureau à distance » est remplacé par **Windows App**, le client RDP officiel de Microsoft pour macOS. Le tableau des correspondances ci-dessous détaille chaque adaptation. Les principes étudiés (activation du service, contrôle des accès, pare-feu, connexion et options du client, client Linux Remmina) restent les mêmes.

---

## Présentation

Un serveur RDP a été activé sur une machine Linux, puis utilisé depuis deux clients : le client RDP officiel de Microsoft sur macOS, et le client Linux Remmina. La prise de contrôle à distance fonctionne avec les deux clients.

**Objectif du TP :** configurer et utiliser RDP pour accéder à un ordinateur à distance de manière sécurisée.

## Environnement de travail

| Machine | Rôle | Système | Adresse |
|---|---|---|---|
| VM Ubuntu `karolfall` (dans UTM) | Serveur RDP + client Linux (Remmina) | Ubuntu 26.04.1 LTS | 192.168.64.18, port 3390 |
| MacBook Air (machine hôte) | Client RDP (Windows App) | macOS | 192.168.64.1 |

## Correspondances entre le sujet et le travail réalisé

| Étape du sujet (Windows) | Réalisation (Ubuntu + Mac) |
|---|---|
| **1.1** Vérifier l'édition de Windows (Pro, Enterprise, Education) | Vérifier la version d'Ubuntu et la présence du serveur RDP intégré (`gnome-remote-desktop`) |
| **1.2** Paramètres → Système → Bureau à distance → Activer | Paramètres → Système → Bureau à distance → onglet **Partage du bureau** → Activer |
| **1.2** Noter l'adresse IP ou le nom de l'ordinateur | IP `192.168.64.18`, nom `karolfall`, port **3390** |
| **1.3** Sélectionner les utilisateurs autorisés | Définir l'identifiant et le mot de passe RDP dans le même panneau |
| **1.4** Pare-feu Windows Defender : règles Bureau à distance TCP-In et UDP-In | Pare-feu `ufw` : règles `3390/tcp` et `3390/udp` en ALLOW IN |
| **Partie 2** Client Windows « Connexion Bureau à distance » (`mstsc`) | **Windows App** sur macOS (client RDP officiel de Microsoft) |
| **2.3** Options : Affichage, Ressources locales, Expérience | Fiche du PC dans Windows App : onglets Display, Devices & Audio, Folders |
| **Partie 3** Client Linux Remmina | Remmina installé sur l'Ubuntu, connexion en **boucle locale** vers le serveur de la même machine |
| **Partie 4** RDP intégré à VirtualBox | Non reproductible (la VM tourne dans UTM) ; objectif atteint autrement (voir Partie 4) |

---

## Partie 1 – Activer le Bureau à distance sur le serveur

### 1.1 Vérification de la version et du serveur RDP

```bash
lsb_release -a
systemctl --user status gnome-remote-desktop --no-pager
```

La machine est sous **Ubuntu 26.04.1 LTS**. Le serveur RDP intégré (GNOME Remote Desktop) est installé mais **inactif** : c'est l'équivalent d'un Windows Pro dont le Bureau à distance n'est pas encore activé.

![Figure 1 – Version d'Ubuntu et serveur RDP inactif](images/figure-1.png)

*Figure 1 – Version d'Ubuntu et serveur RDP inactif*

### 1.2 et 1.3 Activation du Bureau à distance et configuration de l'accès

Dans **Paramètres → Système → Bureau à distance → Partage du bureau** :

- **Partage du bureau** et **Contrôle à distance** sont activés (sans le contrôle, le client pourrait voir l'écran mais pas le commander) ;
- le panneau indique le nom d'hôte `karolfall` et le **port 3390** ;
- un **nom d'utilisateur** (`karolbiranefall`) et un **mot de passe** RDP sont définis : seul un client qui les connaît peut se connecter. C'est l'équivalent du choix des utilisateurs autorisés sous Windows.

![Figure 2 – Bureau à distance activé dans les Paramètres d'Ubuntu](images/figure-2.png)

*Figure 2 – Bureau à distance activé dans les Paramètres d'Ubuntu*

Vérification en ligne de commande :

```bash
grdctl status
systemctl --user status gnome-remote-desktop --no-pager
```

RDP est **enabled**, avec une authentification par identifiants et un certificat TLS : contrairement à VNC, les échanges RDP sont chiffrés. Le service est désormais **active (running)**. `grdctl` affiche le port configuré 3389 avec « Negotiate port: yes » : ce port étant réservé à l'onglet « Connexion à distance », le service a pris le port suivant, **3390**.

![Figure 3 – Configuration RDP et service actif](images/figure-3.png)

*Figure 3 – Configuration RDP et service actif*

### 1.4 Paramètres du pare-feu

Les règles TCP-In et UDP-In de Windows sont reproduites avec le pare-feu `ufw`. Le port SSH est autorisé en premier pour ne pas couper l'accès à distance.

```bash
sudo ufw allow 22/tcp
sudo ufw allow 3390/tcp
sudo ufw allow 3390/udp
sudo ufw enable
sudo ufw status verbose
sudo ss -tulnp | grep 3390
```

Le pare-feu est actif et autorise le port 3390 en TCP et en UDP (IPv4 et IPv6). Le serveur `gnome-remote-desktop` écoute en TCP sur le port 3390 ; il n'utilise pas l'UDP, la règle UDP est ajoutée par correspondance avec le sujet.

![Figure 4 – Règles du pare-feu et port 3390 en écoute](images/figure-4.png)

*Figure 4 – Règles du pare-feu et port 3390 en écoute*

---

## Partie 2 – Connexion au serveur RDP depuis le client

### 2.1 Outil de connexion Bureau à distance

Sur macOS, l'équivalent de « Connexion Bureau à distance » est **Windows App**, le client RDP officiel de Microsoft (ex-Microsoft Remote Desktop), installé gratuitement depuis l'App Store.

![Figure 5 – Windows App sur macOS](images/figure-5.png)

*Figure 5 – Windows App sur macOS*

### 2.2 Saisie des informations de connexion

Un PC est ajouté avec l'adresse `192.168.64.18:3390`. Le port doit être précisé, sinon le client utilise le port 3389 de Windows. À la connexion, le client demande l'identifiant et le mot de passe RDP, puis affiche un avertissement de certificat (certificat auto-signé du serveur), accepté après vérification.

![Figure 6 – Serveur ajouté dans Windows App](images/figure-6.png)

*Figure 6 – Serveur ajouté dans Windows App*

Les premières tentatives ont échoué : la fenêtre se fermait sans message. Le journal du serveur indiquait « **Session creation inhibited** ». L'écran de la VM s'était éteint et verrouillé pendant l'inactivité, ce qui bloque le partage du bureau. Une fois l'écran de la VM réactivé et déverrouillé, la connexion a fonctionné.

```bash
journalctl --user -u gnome-remote-desktop -n 30 --no-pager
```

![Figure 7 – Journal du serveur : session refusée pendant le verrouillage de l'écran](images/figure-7.png)

*Figure 7 – Journal du serveur : session refusée pendant le verrouillage de l'écran*

![Figure 8 – Session RDP ouverte dans Windows App](images/figure-8.png)

*Figure 8 – Session RDP ouverte dans Windows App*

### 2.3 Options de connexion

Les options « Afficher les options » de Windows se trouvent dans la fiche du PC (clic droit → Edit) :

| Option du sujet | Équivalent dans Windows App | Réglage choisi |
|---|---|---|
| Affichage : résolution, profondeur de couleur | Onglet **Display** | Fenêtre adaptée à la session, couleurs **High (32 bit)** |
| Ressources locales : son, presse-papiers | Onglet **Devices & Audio** | Presse-papiers bidirectionnel, son sur le Mac, imprimantes et micro redirigés |
| Ressources locales : lecteurs | Onglet **Folders** | Dossier Documents du Mac partagé |
| Expérience : qualité selon la bande passante | Réglée automatiquement par Windows App | — |

![Figure 9 – Options d'affichage de la connexion](images/figure-9.png)

*Figure 9 – Options d'affichage de la connexion*

### 2.4 Prise de contrôle à distance

Le bureau du serveur est utilisé depuis le Mac comme si l'on était devant : terminal, gestionnaire de fichiers et Paramètres ouverts à distance. La commande `hostname` renvoie `karolfall`, ce qui confirme que c'est bien le serveur qui est contrôlé.

Le **presse-papiers** ne fonctionne pas entre Windows App et le serveur RDP d'Ubuntu : ces options sont conçues pour un serveur Windows, et le serveur d'Ubuntu ne les prend pas toutes en charge.

![Figure 10 – Applications, fichiers et paramètres utilisés à distance](images/figure-10.png)

*Figure 10 – Applications, fichiers et paramètres utilisés à distance*

---

## Partie 3 – Connexion depuis un client Linux

### 3.1 Installation de Remmina

Les commandes du sujet ont été utilisées telles quelles :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp -y
remmina --version
```

Remmina 1.4.43 est installé. Les messages `Gdk-CRITICAL` viennent de l'exécution depuis un terminal sans affichage graphique et sont sans conséquence.

![Figure 11 – Installation de Remmina](images/figure-11.png)

*Figure 11 – Installation de Remmina*

### 3.2 et 3.3 Configuration et test de la connexion

La seule machine Linux disponible étant le serveur lui-même, Remmina se connecte en **boucle locale** :

- Protocole : **RDP – Remote Desktop Protocol** ;
- Serveur : `127.0.0.1:3390` ;
- Identifiant et mot de passe RDP, puis **Enregistrer et se connecter** ;
- le certificat du serveur est accepté, comme dans le sujet.

La connexion s'établit : le bureau partagé s'affiche dans Remmina, qui s'affiche lui-même dans ce bureau, d'où l'effet de « miroir à l'infini ». Cet effet prouve que le client Linux reçoit bien l'image transmise par le serveur RDP. Les options de qualité, de mise à l'échelle et de plein écran de Remmina ont ensuite été testées.

![Figure 12 – Connexion Remmina en boucle locale (effet miroir)](images/figure-12.png)

*Figure 12 – Connexion Remmina en boucle locale (effet miroir)*

---

## Partie 4 – Service RDP pour l'accès à une machine virtuelle

### Ce que demande le sujet

VirtualBox intègre son propre serveur RDP (« Remote Display »). Activé dans les réglages d'une VM, il permet de se connecter en RDP à l'adresse de la machine physique : c'est l'hyperviseur qui transmet l'écran de la VM, quel que soit le système installé dedans.

### Pourquoi l'étape ne peut pas être reproduite à l'identique

La VM de ce TP fonctionne sous **UTM** (hyperviseur pour macOS), et non sous VirtualBox. UTM ne possède pas de serveur RDP intégré.

### Solution retenue

L'objectif de la Partie 4, **accéder à une machine virtuelle à distance via RDP**, est atteint par une autre voie : le serveur RDP de tout le TP **est** une machine virtuelle, à laquelle on accède depuis la machine hôte avec Windows App. La différence porte sur l'élément qui fournit le service RDP :

| | Sujet (VirtualBox) | Ce TP (UTM) |
|---|---|---|
| Qui fournit le RDP | L'**hyperviseur** (VirtualBox Remote Display) | Le **système invité** (GNOME Remote Desktop) |
| Adresse de connexion | IP de la machine physique, port 3389 | IP de la VM, `192.168.64.18:3390` |
| Disponible avant le démarrage du système | Oui | Non, Ubuntu doit avoir démarré avec une session ouverte |
| Résultat | Bureau de la VM sur le client RDP | Bureau de la VM sur le client RDP |

La figure ci-dessous montre côte à côte la fenêtre de la VM dans UTM (« Linux 2 ») et la même VM affichée dans Windows App.

![Figure 13 – La VM dans UTM et la même VM affichée via RDP dans Windows App](images/figure-13.png)

*Figure 13 – La VM dans UTM et la même VM affichée via RDP dans Windows App*

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Aucune machine Windows Pro disponible | Matériel personnel : uniquement des Mac | Serveur RDP intégré à Ubuntu, avec une correspondance pour chaque étape |
| Port 3390 au lieu de 3389 | Le port 3389 est réservé à l'onglet « Connexion à distance » d'Ubuntu | Utilisation du port 3390 dans le pare-feu et dans le client (`192.168.64.18:3390`) |
| Hésitation entre « Partage du bureau » et « Connexion à distance » | « Connexion à distance » ouvre une session seulement si l'utilisateur n'est pas déjà connecté | Choix de « Partage du bureau », qui utilise la session déjà ouverte |
| La connexion se fermait après l'avertissement de certificat | « Session creation inhibited » : écran de la VM éteint et verrouillé | Garder l'écran de la VM allumé et déverrouillé (ou désactiver la mise en veille avec `gsettings`) |
| Presse-papiers non fonctionnel | Fonction non prise en charge entre Windows App et le serveur RDP d'Ubuntu | Limite constatée et documentée |
| Pas de second ordinateur Linux pour Remmina | Le seul Linux disponible est le serveur | Connexion Remmina en boucle locale (`127.0.0.1:3390`) |
| Partie 4 impossible avec VirtualBox | La VM tourne sous UTM, sans RDP intégré | Accès RDP direct à la VM ; comparaison des deux approches |

## Conclusion

Ce TP montre qu'RDP est un protocole de bureau à distance qui ne se limite pas à Windows : un serveur Linux peut le proposer, et un client macOS ou Linux peut s'y connecter. Contrairement à VNC, RDP chiffre ses échanges avec TLS et authentifie le serveur par un certificat, ce qui explique l'avertissement affiché à la première connexion. Les adaptations réalisées ont permis de couvrir chaque étape du sujet : activation du service, contrôle des accès, pare-feu, connexion depuis deux clients différents et accès RDP à une machine virtuelle.
