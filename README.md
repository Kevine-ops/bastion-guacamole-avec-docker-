# Bastion d’administration avec Apache Guacamole 1.6.0

**Déploiement et sécurisation – Installation, configuration, accès distant et sécurisation**

| | |
|---|---|
| **Environnement** | Ubuntu Server 24.04 – Docker – PostgreSQL 16 – Apache Guacamole 1.6.0 – Nginx – Certbot |
| **Protocoles d’accès** | SSH et RDP |
| **Virtualisation** | Oracle VirtualBox |
| **Objectif** | Mettre en place un bastion d’administration centralisé permettant d’accéder à plusieurs machines à distance depuis une interface Web sécurisée. |
| **Auteur** | KANDZA Vann Kevine René – Licence 3 Réseaux, Télécommunications & Cybersécurité |

> Versions Word et PDF de cette documentation : dossier [`docs/`](docs/).

## 1. PRÉSENTATION DU PROJET

### 1.1. Contexte

Dans une infrastructure informatique, les administrateurs doivent pouvoir accéder à plusieurs serveurs et équipements à distance. L’utilisation directe de plusieurs outils d’administration peut rendre la gestion des accès difficile et augmenter la surface d’exposition du réseau.

Pour répondre à ce besoin, ce projet consiste à déployer Apache Guacamole, une solution open source permettant d’accéder à des machines distantes depuis un navigateur Web, sans installer de client spécifique sur le poste utilisateur.

Guacamole joue ici le rôle de bastion d’administration. Il centralise les connexions SSH et RDP et permet de contrôler les utilisateurs autorisés à accéder aux différentes machines.

### 1.2. Objectifs

- Déployer Apache Guacamole sur Ubuntu Server 24.04.
- Utiliser Docker pour isoler et gérer les différents services.
- Utiliser PostgreSQL pour stocker les informations de configuration.
- Centraliser les connexions SSH et RDP.
- Permettre l’accès à un serveur Linux via SSH.
- Permettre l’accès à un serveur Windows via RDP.
- Mettre en place plusieurs comptes utilisateurs avec des permissions différentes.
- Configurer Nginx comme reverse proxy.
- Sécuriser l’accès Web avec HTTPS et un certificat Let’s Encrypt.
- Limiter l’exposition des services sur le réseau.

## 2. ARCHITECTURE DE L’INFRASTRUCTURE

### 2.1. Architecture générale

L’infrastructure repose sur une machine Ubuntu Server qui héberge les services Docker nécessaires au fonctionnement de Guacamole.

Les différents composants sont :

- **Ubuntu Server 24.04** : serveur hébergeant le bastion.
- **Docker Engine** : moteur d’exécution des conteneurs.
- **Apache Guacamole** : interface Web d’administration.
- **guacd** : service intermédiaire qui établit les connexions distantes.
- **PostgreSQL 16** : système de gestion de base de données.
- **Nginx** : reverse proxy chargé de recevoir les connexions Web.
- **Certbot** : outil de gestion des certificats HTTPS.
- **Windows Server** : machine distante accessible en RDP.
- **Ubuntu Server distant** : machine accessible en SSH.

### 2.2. Schéma logique

```text
POSTE ADMINISTRATEUR
        ↓
Navigateur Web
        ↓
HTTPS – Port 443
        ↓
Nginx – Reverse Proxy
        ↓
Apache Guacamole – Port local 8080
        ↓
guacd – Communication interne Docker
        ↓
Machines distantes
        ↓
Ubuntu Server : SSH – Port 22  |  Windows Server : RDP – Port 3389
```

PostgreSQL est utilisé pour conserver les données de configuration et les informations des utilisateurs.

> [!IMPORTANT]
> **Important :** PostgreSQL et guacd ne doivent pas être directement exposés à Internet. Le port 8080 de Guacamole est également limité à l’accès local par Nginx.

## 3. PRÉREQUIS TECHNIQUES

### 3.1. Configuration matérielle

Une machine virtuelle Ubuntu Server disposant de ressources suffisantes pour exécuter Docker et les services associés.

**Configuration indicative :**

- **Processeur** : 2 vCPU minimum.
- **Mémoire vive** : 4 Go recommandés pour le laboratoire.
- **Stockage** : 25 Go minimum.
- **Système** : Ubuntu Server 24.04 LTS.
- **Connexion réseau** : interface réseau adaptée à l’accès aux machines distantes.

### 3.2. Logiciels nécessaires

- Oracle VirtualBox.
- Ubuntu Server 24.04.
- Docker Engine.
- Docker Compose Plugin.
- Apache Guacamole 1.6.0.
- PostgreSQL 16.
- Nginx.
- Certbot.

## 4. PRÉPARATION DU SERVEUR UBUNTU

### 4.1. Mise à jour du système

Après l’installation d’Ubuntu Server, ouvrir une session terminal et exécuter :

```bash
sudo apt update
sudo apt upgrade -y
```

Installer les outils nécessaires :

```bash
sudo apt install curl wget gnupg ca-certificates \
lsb-release apt-transport-https nano openssl net-tools \
iputils-ping dnsutils netcat-openbsd -y
```

### 4.2. Vérification de l’adresse IP

Afficher les interfaces réseau :

```bash
ip addr
```

Afficher la route par défaut :

```bash
ip route
```

Tester la connectivité :

```bash
ping -c 4 8.8.8.8
```

Tester la résolution DNS :

```bash
ping -c 4 google.com
```

> [!NOTE]
> **Remarque :** dans le laboratoire, l’interface réseau principale d’Ubuntu est configurée en mode pont (Bridged Adapter). Une seconde interface Host-only peut être ajoutée pour communiquer avec le réseau privé des machines virtuelles.

## 5. INSTALLATION DE DOCKER

### 5.1. Préparation du dépôt officiel

Installer les dépendances :

```bash
sudo apt update
sudo apt install ca-certificates curl -y
```

Créer le répertoire des clés :

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Télécharger la clé officielle Docker :

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

Définir les permissions :

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Ajouter le dépôt Docker :

```bash
echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Actualiser les dépôts :

```bash
sudo apt update
```

### 5.2. Installation des composants Docker

```bash
sudo apt install docker-ce docker-ce-cli \
containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Activer Docker au démarrage :

```bash
sudo systemctl enable --now docker
```

Vérifier le fonctionnement :

```bash
sudo systemctl status docker
```

Vérifier les versions :

```bash
docker --version
docker compose version
```

Tester Docker :

```bash
sudo docker run hello-world
```

## 6. DÉPLOIEMENT D’APACHE GUACAMOLE AVEC DOCKER

### 6.1. Création du répertoire du projet

Créer le répertoire de travail :

```bash
sudo mkdir -p /opt/guacamole
```

Définir les permissions :

```bash
sudo chown -R $USER:$USER /opt/guacamole
```

Accéder au répertoire :

```bash
cd /opt/guacamole
```

### 6.2. Création des variables d’environnement

Générer un mot de passe aléatoire :

```bash
POSTGRES_PASSWORD=$(openssl rand -hex 24)
```

Créer le fichier .env :

```bash
printf 'POSTGRES_DB=guacdb\nPOSTGRES_USER=guacuser\nPOSTGRES_PASSWORD=%s\n' "$POSTGRES_PASSWORD" > .env
```

Protéger le fichier :

```bash
chmod 600 .env
```

Supprimer la variable temporaire de la session :

```bash
unset POSTGRES_PASSWORD
```

Le fichier .env contient les paramètres de connexion à PostgreSQL.

> [!WARNING]
> **Attention :** ne jamais publier ce fichier sur GitHub. Il contient des informations confidentielles.

### 6.3. Création du fichier Docker Compose

Créer le fichier :

```bash
nano docker-compose.yml
```

Insérer la configuration suivante :

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: guac-postgres
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
  guacd:
    image: guacamole/guacd:1.6.0
    container_name: guac-guacd
    restart: unless-stopped
  guacamole:
    image: guacamole/guacamole:1.6.0
    container_name: guac-web
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
      guacd:
        condition: service_started
    environment:
      GUACD_HOSTNAME: guacd
      POSTGRESQL_ENABLED: "true"
      POSTGRESQL_HOSTNAME: postgres
      POSTGRESQL_DATABASE: ${POSTGRES_DB}
      POSTGRESQL_USERNAME: ${POSTGRES_USER}
      POSTGRESQL_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:8080:8080"
volumes:
  postgres-data:
```

Enregistrer le fichier.

**Explication :**

- postgres héberge la base de données.
- guacd gère les connexions distantes.
- guacamole héberge l’application Web.
- postgres-data conserve les données même après la recréation des conteneurs.
- Le port 8080 est publié uniquement sur 127.0.0.1 afin que l’accès Web passe par Nginx.

### 6.4. Génération du schéma PostgreSQL

Guacamole doit disposer de ses tables de base de données avant de pouvoir fonctionner avec PostgreSQL.

Générer le script d’initialisation :

```bash
sudo docker run --rm guacamole/guacamole:1.6.0 \
/opt/guacamole/bin/initdb.sh --postgresql \
> /opt/guacamole/initdb.sql
```

Vérifier la présence du fichier :

```bash
ls -lh initdb.sql
```

Démarrer PostgreSQL :

```bash
sudo docker compose up -d postgres
```

Vérifier son état :

```bash
sudo docker compose ps
```

Importer le schéma :

```bash
sudo docker compose exec -T postgres sh -c \
'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
< /opt/guacamole/initdb.sql
```

### 6.5. Démarrage de l’ensemble des services

Lancer les conteneurs :

```bash
sudo docker compose up -d
```

Vérifier leur état :

```bash
sudo docker compose ps
```

Consulter les journaux :

```bash
sudo docker compose logs
```

Consulter les journaux de Guacamole :

```bash
sudo docker compose logs guacamole
```

Consulter ceux de PostgreSQL :

```bash
sudo docker compose logs postgres
```

## 7. PREMIÈRE CONNEXION À GUACAMOLE

### 7.1. Accès à l’interface Web

Avant la configuration HTTPS, l’application est accessible localement depuis le serveur à l’adresse :

```text
http://127.0.0.1:8080/guacamole/
```

Pour tester depuis le poste administrateur, on peut utiliser un tunnel SSH ou passer temporairement par une configuration réseau de laboratoire adaptée. En production, l’accès doit passer par Nginx.

![Figure 5](images/fig05.jpg)

*Figure 5 : Interface de connexion Apache Guacamole 1.6.0.*

### 7.2. Identifiants initiaux

Les identifiants par défaut sont :

- **Nom d’utilisateur** : guacadmin
- **Mot de passe** : guacadmin

Après la première connexion, modifier immédiatement le mot de passe du compte administrateur.

> [!TIP]
> **Recommandation :** créer un compte administrateur personnel distinct et conserver le compte initial comme compte de secours, avec un mot de passe robuste et conservé en sécurité.

![Figure 6](images/fig06.jpg)

*Figure 6 : Tableau de bord Guacamole après authentification (compte guacadmin) : connexions récentes et liste des connexions Ubuntu-SSH, Windows11-VM et Windowsserver22-VM.*

## 8. CONFIGURATION DES CONNEXIONS DISTANTES

### 8.1. Connexion SSH vers Ubuntu Server

Dans l’interface Guacamole :

1. Accéder aux paramètres.
2. Ouvrir la section des connexions.
3. Ajouter une nouvelle connexion.
4. Choisir le protocole SSH.
5. Renseigner les informations suivantes.

**Paramètres :**

| Champ | Valeur |
|---|---|
| Nom | Ubuntu-SSH |
| Protocole | SSH |
| Nom d’hôte | Adresse IP du serveur Ubuntu distant |
| Port | 22 |
| Nom d’utilisateur | Compte Linux autorisé |
| Mot de passe | Mot de passe du compte Linux |

Enregistrer la connexion.

Cliquer ensuite sur la connexion créée pour tester l’accès au serveur Linux.

![Figure 9](images/fig09.jpg)

*Figure 9 : Session SSH ouverte depuis le navigateur via la connexion Ubuntu-SSH, avec un test de connectivité vers le port 3389 de Windows Server (connexion réussie).*

**Vérification préalable sur le serveur distant :**

```bash
sudo systemctl status ssh
```

Si le serveur SSH n’est pas installé :

```bash
sudo apt update
sudo apt install openssh-server -y
```

Activer le service :

```bash
sudo systemctl enable --now ssh
```

Vérifier l’écoute du port :

```bash
sudo ss -tlnp | grep :22
```

Tester la connectivité depuis le serveur Guacamole :

```bash
nc -vz ADRESSE_IP_UBUNTU 22
```

Remplacer ADRESSE_IP_UBUNTU par l’adresse réelle de la machine distante.

### 8.2. Connexion RDP vers Windows Server

La deuxième connexion permet d’administrer un serveur Windows à distance.

Sur Windows Server :

1. Ouvrir le Gestionnaire de serveur.
2. Accéder aux propriétés du serveur local.
3. Activer le Bureau à distance.
4. Autoriser les comptes nécessaires.
5. Vérifier que le pare-feu Windows autorise le Bureau à distance.

Vérifier que le service RDP fonctionne et que le port 3389 est accessible.

Depuis Ubuntu, tester la connectivité :

```bash
nc -vz ADRESSE_IP_WINDOWS 3389
```

Dans Guacamole :

1. Ajouter une nouvelle connexion.
2. Choisir le protocole RDP.
3. Renseigner les paramètres.

| Champ | Valeur |
|---|---|
| Nom | Windows-Server-RDP |
| Protocole | RDP |
| Nom d’hôte | Adresse IP de Windows Server |
| Port | 3389 |
| Nom d’utilisateur | Compte Windows autorisé |
| Mot de passe | Mot de passe du compte |
| Domaine | Nom du domaine si nécessaire |

Enregistrer la connexion et effectuer un test.

> [!NOTE]
> **Remarque :** si Windows Server appartient à un domaine Active Directory, les informations d’authentification doivent correspondre au compte et au domaine configurés.

## 9. GESTION DES UTILISATEURS ET DES AUTORISATIONS

### 9.1. Création des comptes

Pour organiser l’administration, plusieurs comptes ont été créés :

- **guacadmin** : compte initial conservé comme compte de secours.
- **admin-reseau** : compte administrateur utilisé pour la gestion du bastion.
- **technicien** : compte utilisateur disposant uniquement des autorisations nécessaires à ses missions.

### 9.2. Attribution des permissions

Le compte technicien ne doit pas disposer de tous les privilèges administratifs.

Les permissions sont attribuées depuis l’interface de gestion des utilisateurs de Guacamole.

Exemple de politique :

| Utilisateur | Droits |
|---|---|
| admin-reseau | Administration du bastion |
| technicien | Accès aux connexions SSH et RDP autorisées |
| guacadmin | Compte de secours |

Le principe appliqué est celui du moindre privilège : chaque utilisateur ne reçoit que les droits nécessaires à son travail.

### 9.3. Vérification

Se connecter avec le compte technicien.

Vérifier que :

- Les connexions SSH et RDP autorisées sont visibles.
- L’utilisateur peut ouvrir les sessions permises.
- L’utilisateur ne peut pas modifier les paramètres administratifs auxquels il n’a pas accès.

## 10. INSTALLATION ET CONFIGURATION DE NGINX

### 10.1. Installation

Installer Nginx :

```bash
sudo apt update
sudo apt install nginx -y
```

Activer le service :

```bash
sudo systemctl enable --now nginx
```

Vérifier son état :

```bash
sudo systemctl status nginx
```

Vérifier la configuration :

```bash
sudo nginx -t
```

### 10.2. Création du site Guacamole

Créer le répertoire utilisé pour le challenge Let’s Encrypt :

```bash
sudo mkdir -p /var/www/certbot
```

Créer le fichier de configuration :

```bash
sudo nano /etc/nginx/sites-available/guacamole
```

Pour la première étape, utiliser une configuration HTTP :

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name guac.exemple.com;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        proxy_pass http://127.0.0.1:8080/guacamole/;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Remplacer guac.exemple.com par le nom de domaine réellement utilisé.

Activer le site :

```bash
sudo ln -s /etc/nginx/sites-available/guacamole \
/etc/nginx/sites-enabled/guacamole
```

Désactiver le site par défaut si nécessaire :

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Vérifier la configuration :

```bash
sudo nginx -t
```

Recharger Nginx :

```bash
sudo systemctl reload nginx
```

## 11. CONFIGURATION DU CERTIFICAT HTTPS AVEC CERTBOT

### 11.1. Préparation DNS et réseau

Avant de demander le certificat, vérifier les conditions suivantes :

- Le nom de domaine possède un enregistrement DNS A pointant vers l’adresse IP publique.
- Le routeur redirige le port TCP 80 vers le serveur Ubuntu.
- Le serveur Ubuntu est accessible depuis Internet sur le port 80.
- Le nom de domaine correspond exactement à celui indiqué dans Nginx.

Le port 443 doit également être redirigé vers Ubuntu pour l’accès HTTPS final.

### 11.2. Installation de Certbot

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
```

### 11.3. Demande du certificat

Utiliser la méthode webroot :

```bash
sudo certbot certonly --webroot \
-w /var/www/certbot \
-d guac.exemple.com
```

Remplacer le nom de domaine par le domaine réel.

Suivre les instructions de Certbot et fournir une adresse électronique valide.

En cas de réussite, les certificats sont généralement stockés dans :

```text
/etc/letsencrypt/live/guac.exemple.com/fullchain.pem
/etc/letsencrypt/live/guac.exemple.com/privkey.pem
```

Vérifier les certificats :

```bash
sudo certbot certificates
```

## 12. CONFIGURATION FINALE HTTPS AVEC NGINX

Après l’obtention du certificat, modifier le fichier :

```bash
sudo nano /etc/nginx/sites-available/guacamole
```

Utiliser la configuration suivante :

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name guac.exemple.com;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        return 301 https://$host$request_uri;
    }
}
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name guac.exemple.com;
    ssl_certificate /etc/letsencrypt/live/guac.exemple.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/guac.exemple.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    location / {
        proxy_pass http://127.0.0.1:8080/guacamole/;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Adapter les deux chemins de certificats au véritable nom de domaine.

Tester la configuration :

```bash
sudo nginx -t
```

Recharger Nginx :

```bash
sudo systemctl reload nginx
```

Tester HTTPS :

```bash
curl -I https://guac.exemple.com/
```

Enfin, ouvrir dans un navigateur :

```text
https://guac.exemple.com/
```

L’interface Apache Guacamole doit s’afficher avec une connexion HTTPS valide.

> [!IMPORTANT]
> **Important :** l’accès depuis le réseau local peut dépendre de la prise en charge du NAT loopback par le routeur. Il est préférable de tester également depuis un réseau mobile extérieur.

## 13. SÉCURISATION DU BASTION

### 13.1. Limitation des ports exposés

Le bastion doit exposer uniquement les ports nécessaires à son fonctionnement.

| Port | Service | Exposition |
|---|---|---|
| 22 | SSH Ubuntu | Accès d’administration contrôlé |
| 80 | HTTP | Redirection HTTPS et challenge Certbot |
| 443 | HTTPS | Accès Web au bastion |
| 8080 | Guacamole | Local uniquement |
| 5432 | PostgreSQL | Réseau Docker interne |
| 4822 | guacd | Réseau Docker interne |
| 3389 | RDP Windows | Réseau privé uniquement |

Ne jamais rediriger directement les ports 5432, 4822, 8080 ou 3389 depuis Internet.

### 13.2. Vérification du port 8080

Vérifier l’écoute locale :

```bash
sudo ss -tulpn | grep 8080
```

Le port doit être associé à 127.0.0.1:8080 et non à une écoute publique sur toutes les interfaces.

### 13.3. Configuration du pare-feu UFW

Vérifier l’état du pare-feu :

```bash
sudo ufw status verbose
```

Si UFW est actif, vérifier que les règles nécessaires sont présentes.

Autoriser SSH avant d’activer UFW afin de ne pas perdre l’accès distant :

```bash
sudo ufw allow OpenSSH
```

Autoriser HTTP et HTTPS :

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Activer UFW si nécessaire :

```bash
sudo ufw enable
```

Vérifier les règles :

```bash
sudo ufw status numbered
```

> [!WARNING]
> **Attention :** les règles doivent être adaptées à l’interface et au réseau utilisés. Ne pas ouvrir un port inutilement.

### 13.4. Sécurisation des comptes

- Modifier les mots de passe par défaut.
- Utiliser des mots de passe robustes et uniques.
- Limiter les droits des utilisateurs.
- Ne pas partager les comptes administrateurs.
- Supprimer les comptes devenus inutiles.
- Conserver un compte de secours protégé.
- Privilégier l’authentification par clé SSH lorsque cela est possible.

### 13.5. Protection des informations sensibles

Le fichier .env contient le mot de passe PostgreSQL.

Vérifier ses permissions :

```bash
ls -l /opt/guacamole/.env
```

Il doit rester accessible uniquement au compte autorisé.

Ne jamais publier sur GitHub :

- Le fichier .env.
- Les mots de passe.
- Les clés privées.
- Les certificats privés.
- Les sauvegardes de la base de données.
- Les fichiers contenant des informations sensibles.

## 14. MAINTENANCE ET SUPERVISION

### 14.1. Vérification des conteneurs

```bash
cd /opt/guacamole
sudo docker compose ps
```

### 14.2. Consultation des journaux

Tous les services :

```bash
sudo docker compose logs
```

Guacamole :

```bash
sudo docker compose logs guacamole
```

guacd :

```bash
sudo docker compose logs guacd
```

PostgreSQL :

```bash
sudo docker compose logs postgres
```

### 14.3. Redémarrage des services

```bash
sudo docker compose restart
```

### 14.4. Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

Pour les images Docker, vérifier les nouvelles versions et les notes de publication avant de modifier les versions utilisées.

Ne pas remplacer automatiquement les versions fixes du projet sans vérifier la compatibilité et prévoir une sauvegarde.

### 14.5. Renouvellement du certificat

Vérifier le service de renouvellement :

```bash
sudo systemctl status certbot.timer
```

Tester le renouvellement :

```bash
sudo certbot renew --dry-run
```

## 15. SAUVEGARDE DE LA BASE DE DONNÉES

Une sauvegarde régulière permet de restaurer les comptes et les configurations en cas de panne.

Se placer dans le répertoire du projet :

```bash
cd /opt/guacamole
```

Créer une sauvegarde PostgreSQL :

```bash
sudo docker compose exec -T postgres sh -c \
'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
> "guacdb-$(date +%F).sql"
```

Protéger la sauvegarde :

```bash
sudo chmod 600 guacdb-*.sql
```

Vérifier le fichier :

```bash
ls -lh guacdb-*.sql
```

Il faut également sauvegarder de manière sécurisée :

- docker-compose.yml
- .env
- Les configurations Nginx.
- Les certificats et leurs clés privées, avec une protection appropriée.

Les sauvegardes doivent être conservées dans un emplacement sécurisé distinct du serveur.

> [!WARNING]
> **Attention :** une sauvegarde n’est réellement utile que si une procédure de restauration a été testée.

## 16. PROBLÈMES RENCONTRÉS ET SOLUTIONS

Cette section rassemble les difficultés techniques rencontrées pendant le déploiement et les corrections appliquées.

### 16.1. Problème de résolution DNS sur Ubuntu

**Symptôme :** les commandes apt update échouent avec des erreurs de résolution de noms.

**Diagnostic :**

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Si l’adresse IP répond mais pas le nom de domaine, le problème concerne probablement la résolution DNS.

**Correction :** vérifier la configuration DNS de l’interface réseau et le fonctionnement de systemd-resolved.

### 16.2. Docker Compose introuvable

**Symptôme :**

```text
docker: 'compose' is not a docker command
```

**Correction :** installer le plugin Docker Compose :

```bash
sudo apt install docker-compose-plugin -y
```

Vérifier :

```bash
docker compose version
```

### 16.3. Erreur de permission Docker

**Symptôme :** permission refusée lors de l’exécution d’une commande Docker.

**Correction immédiate :** utiliser sudo :

```bash
sudo docker ps
```

Il est également possible d’ajouter un utilisateur au groupe Docker, mais ce groupe donne des privilèges très élevés, proches de ceux de root. Cette option doit être utilisée avec prudence.

### 16.4. Erreur de connexion PostgreSQL

**Symptôme :** Guacamole ne parvient pas à se connecter à PostgreSQL.

**Vérifications :**

```bash
sudo docker compose ps
sudo docker compose logs postgres
sudo docker compose logs guacamole
```

Vérifier que les variables de connexion sont identiques dans .env et dans la configuration du service Guacamole.

Ne pas exposer le mot de passe dans les captures d’écran ou les journaux partagés.

### 16.5. Base de données non initialisée

**Symptôme :** Guacamole démarre mais les tables nécessaires sont absentes.

**Correction :** générer le schéma avec initdb.sh et l’importer dans PostgreSQL en suivant l’étape 6.4.

### 16.6. Erreur 502 Bad Gateway

**Symptôme :** Nginx affiche une erreur 502.

**Causes possibles :**

- Guacamole n’est pas démarré.
- Le port local 8080 n’est pas disponible.
- Le service Nginx pointe vers une mauvaise adresse.

**Diagnostic :**

```bash
sudo docker compose ps
sudo ss -tulpn | grep 8080
curl -I http://127.0.0.1:8080/guacamole/
```

Vérifier également :

```bash
sudo tail -n 80 /var/log/nginx/error.log
```

### 16.7. Certificat HTTPS introuvable

**Symptôme :** Nginx refuse de démarrer parce que le certificat n’existe pas.

**Correction :** vérifier que Certbot a bien délivré le certificat :

```bash
sudo certbot certificates
```

Les chemins configurés dans Nginx doivent correspondre exactement aux fichiers présents dans /etc/letsencrypt/live/.

### 16.8. Échec du challenge Let’s Encrypt

**Symptôme :** Certbot ne parvient pas à valider le nom de domaine.

**Vérifications :**

- Enregistrement DNS correct.
- Port TCP 80 redirigé vers Ubuntu.
- Nginx accessible depuis Internet.
- Nom de domaine identique dans la commande Certbot et dans Nginx.
- Emplacement /.well-known/acme-challenge/ accessible.

### 16.9. Connexion SSH impossible

**Symptôme :** Guacamole n’arrive pas à joindre le serveur Linux.

**Vérifications :**

```bash
sudo systemctl status ssh
```

Depuis le bastion :

```bash
nc -vz ADRESSE_IP_UBUNTU 22
```

Vérifier l’adresse IP, le port, le pare-feu et les identifiants.

### 16.10. Connexion RDP impossible

**Symptôme :** Guacamole ne parvient pas à ouvrir la session Windows.

**Vérifications :**

```bash
nc -vz ADRESSE_IP_WINDOWS 3389
```

Vérifier :

- L’activation du Bureau à distance.
- Le pare-feu Windows.
- L’adresse IP de Windows Server.
- Les identifiants du compte.
- L’appartenance au domaine, si nécessaire.
- La connectivité entre les réseaux VirtualBox.

### 16.11. Déconnexion pendant une session distante

**Symptôme :** une session SSH ou RDP se ferme après un certain temps.

**Vérifications :**

- Consulter les journaux Guacamole et guacd.
- Vérifier la stabilité du réseau.
- Vérifier les délais d’attente du reverse proxy.
- Vérifier la disponibilité de la machine distante.

Les paramètres proxy_read_timeout et proxy_send_timeout de Nginx peuvent être ajustés selon les besoins.

## 17. RÉSULTATS OBTENUS

À l’issue du déploiement, les résultats suivants ont été obtenus dans le laboratoire :

- Installation d’Ubuntu Server 24.04 comme serveur hôte.
- Déploiement des services avec Docker Compose.
- Installation d’Apache Guacamole 1.6.0.
- Configuration de PostgreSQL 16.
- Création et initialisation de la base de données.
- Accès à l’interface Web de Guacamole.
- Création de comptes utilisateurs distincts.
- Configuration d’une connexion SSH vers Ubuntu Server.
- Configuration d’une connexion RDP vers Windows Server.
- Mise en place d’une gestion des autorisations.
- Installation et configuration de Nginx.
- Obtention d’un certificat HTTPS avec Certbot.
- Limitation du port 8080 à l’accès local.
- Préparation des règles de pare-feu et des sauvegardes.

> [!WARNING]
> **État final à documenter :** confirmer les tests d’accès HTTPS depuis un réseau extérieur, le renouvellement du certificat et la restauration d’une sauvegarde avant de présenter ces points comme entièrement validés.

## 18. CONCLUSION

Ce projet a permis de mettre en place un bastion d’administration centralisé reposant sur Apache Guacamole, Docker et PostgreSQL.

L’infrastructure permet d’administrer plusieurs machines distantes depuis une interface Web unique, en utilisant les protocoles SSH et RDP.

L’intégration de Nginx et de Certbot permet de sécuriser l’accès Web avec HTTPS. La gestion des comptes et des permissions apporte un contrôle supplémentaire sur les accès aux ressources administrées.

Ce laboratoire constitue une mise en pratique de plusieurs compétences en administration systèmes et réseaux, virtualisation, gestion des services, administration Linux et sécurisation des accès distants.

## 19. DOCUMENTATION OFFICIELLE

- [Apache Guacamole](https://guacamole.apache.org/doc/gug/)
- [Installation Docker sur Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Documentation Nginx](https://nginx.org/en/docs/)
- [Certbot](https://certbot.eff.org/)
- [PostgreSQL](https://www.postgresql.org/docs/)

---

*Les captures d’écran ci-dessus (figures 5, 6 et 9) proviennent du laboratoire. Ne jamais publier le fichier `.env`, les mots de passe, les clés privées ni les sauvegardes de la base de données dans le dépôt.*
