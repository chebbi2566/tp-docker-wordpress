# TP Docker : WordPress + MySQL

TP du module **Virtualisation & conteneurs Docker** (EPSI Toulouse).

Objectif : déployer un WordPress relié à une base MySQL avec Docker, prouver que les données survivent à la suppression des conteneurs grâce aux volumes, puis industrialiser la stack (Dockerfile, Health Check, limites de ressources, `.env`, Docker Compose, phpMyAdmin).

| Niveau | Contenu | Statut |
|---|---|---|
| 1 : Novice | WordPress + MySQL en CLI, réseau, volumes, persistance | ✅ |
| 2 : Engineer | Dockerfile, Health Check, restart policy, limite 512 Mo, `network inspect`, `.env` | ✅ |
| 3 : Architect | `docker-compose.yml`, `up` / `down`, phpMyAdmin sur 8081, MySQL non publié | ✅ |

---

## Sommaire

1. [Environnement](#environnement)
2. [Structure du dépôt](#structure-du-dépôt)
3. [Installation de Docker sur macOS](#installation-de-docker-sur-macos)
4. [Niveau 1 : Novice](#niveau-1--novice)
5. [Niveau 2 : Engineer](#niveau-2--engineer)
6. [Niveau 3 : Architect](#niveau-3--architect)
7. [Erreurs rencontrées et corrections](#erreurs-rencontrées-et-corrections)
8. [Récapitulatif des commandes](#récapitulatif-des-commandes)
9. [Ce que j'ai retenu](#ce-que-jai-retenu)

---

## Environnement

| Élément | Valeur |
|---|---|
| Machine | MacBook Air, puce Apple M4 (architecture arm64) |
| Système | macOS, terminal zsh |
| Moteur Docker | Colima 0.10.3 (sans Docker Desktop) |
| Client Docker | 29.10.2 (Homebrew) |
| Docker Compose | 5.8.1 (Homebrew) |
| Images | `mysql:8.4`, `wordpress`, `phpmyadmin`, `wp-custom` (image construite) |

Noms utilisés dans tout le TP :

| Ressource | Nom |
|---|---|
| Réseau (niveaux 1 et 2) | `wp-net` |
| Réseau (niveau 3, créé par Compose) | `tp-docker_backend` |
| Conteneurs | `db` (MySQL), `wordpress` |
| Volumes | `db-data` (données MySQL), `wp-data` (fichiers WordPress) |
| Ports publiés | `3000` (WordPress), `8081` (phpMyAdmin) |

---

## Structure du dépôt

```
.
├── README.md            # ce compte rendu
├── Dockerfile           # image WordPress personnalisée avec Health Check
├── docker-compose.yml   # toute la stack (niveau 3)
├── .env.example         # modèle des variables (le vrai .env n'est pas publié)
├── .gitignore           # exclut .env
└── captures/            # une capture par commande
```

Pour relancer le projet :

```bash
cp .env.example .env              # puis renseigner les mots de passe
docker volume create db-data
docker volume create wp-data
docker compose up -d
```

---

## Installation de Docker sur macOS

Docker était déjà installé dans une VM Ubuntu, mais pas sur macOS. J'ai choisi **Colima** pour rester 100 % en ligne de commande, sans Docker Desktop. Docker a besoin d'un noyau Linux : Colima démarre une petite VM Linux légère en arrière-plan, et la commande `docker` du Mac lui envoie les instructions.

### 1. Vérifier ce qui est installé

```bash
docker --version
git --version
```

`docker` est introuvable (voir [erreur E1](#e1--docker-command-not-found)), Git est présent (2.50.1).

![Vérification docker et git](captures/01-verif-docker-git.png)

### 2. Vérifier Homebrew

```bash
brew --version
```

![Homebrew](captures/02-brew-version.png)

### 3. Installer Colima et le client Docker

```bash
brew install colima docker
```

Installe `lima` (la virtualisation), `colima` (le moteur) et `docker` (la commande), en version arm64.

![brew install colima docker](captures/03-brew-install-colima-docker.png)

### 4. Démarrer Colima

```bash
colima start
```

Téléchargement de l'image disque, provisioning, puis `done` en 50 secondes environ.

![colima start](captures/04-colima-start.png)

### 5. Tester Docker

```bash
docker run hello-world
```

Le client contacte le démon, qui télécharge l'image `hello-world` (variante **arm64v8**) depuis Docker Hub, crée un conteneur et affiche `Hello from Docker!`.

![hello-world](captures/05-docker-hello-world.png)

---

## Niveau 1 : Novice

### Étape 1 : créer un réseau dédié

```bash
docker network create wp-net
docker network ls
```

Un réseau `bridge` dédié permet aux conteneurs de se joindre **par leur nom** grâce au DNS interne de Docker. Par défaut, un conteneur est isolé des autres.

![Réseau wp-net](captures/06-network-create.png)

### Étape 2 : créer les volumes

```bash
docker volume create db-data
docker volume create wp-data
docker volume ls
```

Sans volume, les données sont perdues à la suppression du conteneur. Les volumes nommés sont gérés par Docker et existent indépendamment des conteneurs.

![Volumes](captures/07-volume-create.png)

### Étape 3 : lancer MySQL (volume + mot de passe)

```bash
docker run -d --name db --network wp-net \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wp \
  -e MYSQL_PASSWORD=pass123 \
  -v db-data:/var/lib/mysql \
  mysql:8.4
```

| Option | Rôle |
|---|---|
| `-d` | lancement en arrière-plan |
| `--name db` | nom du conteneur, utilisé par WordPress pour trouver la base |
| `--network wp-net` | branchement sur le réseau dédié |
| `-e ...` | mot de passe root, création de la base `wordpress` et de l'utilisateur `wp` |
| `-v db-data:/var/lib/mysql` | stockage des données MySQL dans le volume |
| `mysql:8.4` | tag fixe plutôt que `latest` (bonne pratique vue en cours) |

Le message `Unable to find image 'mysql:8.4' locally` n'est pas une erreur : Docker télécharge l'image car elle n'est pas encore présente.

![docker run MySQL](captures/08a-run-mysql.png)

```bash
docker ps
```

Le conteneur `db` est `Up`. Les ports `3306/tcp` et `33060/tcp` ne sont **pas publiés** sur l'hôte (pas de `->`) : seule la communication par le réseau Docker est possible.

![docker ps MySQL](captures/08b-docker-ps-mysql.png)

### Étape 4 : lancer WordPress sur le même réseau, avec son volume et le port 3000

```bash
docker run -d --name wordpress --network wp-net \
  -e WORDPRESS_DB_HOST=db:3306 \
  -e WORDPRESS_DB_USER=wp \
  -e WORDPRESS_DB_PASSWORD=pass123 \
  -e WORDPRESS_DB_NAME=wordpress \
  -v wp-data:/var/www/html \
  -p 3000:80 \
  wordpress
```

| Option | Rôle |
|---|---|
| `WORDPRESS_DB_HOST=db:3306` | WordPress joint MySQL **par son nom** `db` |
| identifiants `wp` / `pass123` / `wordpress` | identiques à ceux donnés à MySQL |
| `-v wp-data:/var/www/html` | volume propre à WordPress (fichiers, thèmes, médias) |
| `-p 3000:80` | port 3000 du Mac vers le port 80 du conteneur (Apache) |

![docker run WordPress](captures/09a-run-wordpress.png)

```bash
docker ps
```

Deux conteneurs `Up`, WordPress publié sur `0.0.0.0:3000->80/tcp`.

![docker ps WordPress](captures/09b-docker-ps-wordpress.png)

### Étape 5 : connexion WordPress vers MySQL

La connexion se fait par le réseau `wp-net`, sans adresse IP :

1. WordPress lit `WORDPRESS_DB_HOST=db:3306`
2. il demande au DNS interne de Docker l'adresse de `db`
3. Docker répond avec l'IP du conteneur (172.18.0.2, visible au [niveau 2](#étape-15--inspecter-le-réseau))
4. WordPress ouvre une connexion TCP vers `172.18.0.2:3306` et s'authentifie

La preuve que ça marche : l'installation de WordPress ne demande **aucune** information de base de données.

### Étape 6 : installer WordPress

Sur `http://localhost:3000` : langue français, titre du site « TP docker », identifiant `admin`.

![WordPress installé](captures/10-wordpress-installe.png)

### Étape 7 : créer un article

Article « Mon article de test docker », publié le 18 décembre 2026, contenu : « Cet article doit survivre à la suppression des conteneurs ».

![Article publié](captures/11-article-publie.png)

### Étape 8 : arrêter puis supprimer les conteneurs

```bash
docker stop wordpress db
docker rm wordpress db
docker ps -a
docker volume ls
```

Les conteneurs `db` et `wordpress` n'existent plus (seul l'ancien `hello-world` arrêté reste), mais les volumes `db-data` et `wp-data` sont toujours présents.

![Stop et rm](captures/12-stop-rm-conteneurs.png)

### Étape 9 : relancer et vérifier l'article

Mêmes commandes `docker run` qu'aux étapes 3 et 4, avec les **mêmes volumes**. Pas de téléchargement cette fois : les images sont déjà en local.

![Relance](captures/13a-relance-conteneurs.png)

```bash
docker ps
```

Deux **nouveaux** conteneurs (nouveaux identifiants `19975a05082f` et `a29c02b98a2c`), tous les deux `Up`.

![docker ps après relance](captures/13b-docker-ps-relance.png)

Après rechargement, le site n'affiche pas la page d'installation, et l'article est toujours là : état **Publié**, date d'origine (11 h 51), auteur `admin`.

![Article toujours présent](captures/14a-article-apres-relance-editeur.png)

**Conclusion du niveau 1** : le conteneur est jetable, le volume persiste. La base (dans `db-data`) et les fichiers WordPress (dans `wp-data`) ont survécu à la destruction des conteneurs.

---

## Niveau 2 : Engineer

### Étape 10 : mots de passe dans un fichier `.env`

Les mots de passe ne doivent pas être écrits en dur dans les commandes ou dans l'image. Création du fichier `.env` dans le dossier du projet `~/tp-docker` :

```bash
cat > .env << 'EOF'
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=wordpress
MYSQL_USER=wp
MYSQL_PASSWORD=pass123
WORDPRESS_DB_HOST=db:3306
WORDPRESS_DB_USER=wp
WORDPRESS_DB_PASSWORD=pass123
WORDPRESS_DB_NAME=wordpress
EOF
cat .env
```

![Fichier .env](captures/15-env.png)

Le fichier avait d'abord été créé dans le mauvais dossier (voir [erreur E4](#e4--env-créé-dans-le-mauvais-dossier)) :

```bash
mkdir -p ~/tp-docker
mv ~/.env ~/tp-docker/
cd ~/tp-docker
ls -a
```

![.env déplacé](captures/15b-env-deplace.png)

Dans ce dépôt, le vrai `.env` est exclu par le `.gitignore`. Seul un modèle `.env.example` est publié.

### Étape 11 : Dockerfile basé sur WordPress, avec Health Check

```dockerfile
# Image de base : WordPress officiel
FROM wordpress

# Health Check : verifie toutes les 30 s que WordPress repond
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS -o /dev/null http://localhost/wp-login.php || exit 1

# Port utilise par Apache dans le conteneur
EXPOSE 80
```

| Paramètre | Rôle |
|---|---|
| `--interval=30s` | un test toutes les 30 secondes |
| `--timeout=5s` | un test qui dépasse 5 s compte comme un échec |
| `--start-period=30s` | délai de grâce au démarrage |
| `--retries=3` | 3 échecs consécutifs font passer le conteneur `unhealthy` |
| `curl -fsS ... wp-login.php` | `-f` fait échouer curl si le code HTTP est une erreur |

![Dockerfile](captures/16-dockerfile.png)

### Étape 12 : construire l'image

```bash
docker build -t wp-custom .
docker images
```

L'image `wp-custom:latest` apparaît à côté des images téléchargées.

![Build](captures/17-build-images.png)

### Étape 13 : recréer les conteneurs avec `.env`, restart policy et limite mémoire

```bash
docker stop wordpress db
docker rm wordpress db
```

![Stop et rm niveau 2](captures/18-stop-rm-niveau2.png)

```bash
docker run -d --name db --network wp-net \
  --env-file .env \
  --restart unless-stopped \
  -v db-data:/var/lib/mysql \
  mysql:8.4

docker run -d --name wordpress --network wp-net \
  --env-file .env \
  --restart unless-stopped \
  --memory 512m \
  -v wp-data:/var/www/html \
  -p 3000:80 \
  wp-custom
```

| Option | Rôle |
|---|---|
| `--env-file .env` | variables lues dans le fichier, plus de mot de passe dans la commande |
| `--restart unless-stopped` | relance automatique en cas de crash ou de redémarrage de Docker, sauf arrêt manuel |
| `--memory 512m` | WordPress limité à 512 Mo de RAM |
| `wp-custom` | notre image avec le Health Check |

![Run niveau 2](captures/19-run-env-restart-memory.png)

```bash
docker ps
```

WordPress tourne avec l'image `wp-custom` et il est **`(healthy)`**.

![Healthy](captures/20-docker-ps-healthy.png)

### Étape 14 : vérifier la limite mémoire et la restart policy

```bash
docker stats --no-stream wordpress
docker inspect wordpress --format 'Restart: {{.HostConfig.RestartPolicy.Name}} | Memoire: {{.HostConfig.Memory}} octets | Sante: {{.State.Health.Status}}'
```

Résultats :
- `MEM USAGE / LIMIT` : **74.35MiB / 512MiB**
- `Restart: unless-stopped | Memoire: 536870912 octets | Sante: healthy` (536 870 912 octets = 512 Mio)

![Stats et inspect](captures/21-stats-inspect.png)

### Étape 15 : inspecter le réseau

```bash
docker network inspect wp-net
```

| Élément | Valeur |
|---|---|
| Driver | `bridge` |
| Sous-réseau | `172.18.0.0/16` |
| Passerelle | `172.18.0.1` |
| `db` | `172.18.0.2` |
| `wordpress` | `172.18.0.3` |

Les deux conteneurs sont sur le même réseau. C'est l'adresse `172.18.0.2` que Docker renvoie quand WordPress demande `db`.

![Network inspect](captures/22-network-inspect.png)

---

## Niveau 3 : Architect

### Étape 16 : décrire toute la stack dans `docker-compose.yml`

On supprime d'abord les conteneurs lancés à la main :

```bash
docker stop wordpress db
docker rm wordpress db
```

![Stop et rm niveau 3](captures/23-stop-rm-niveau3.png)

Fichier [`docker-compose.yml`](docker-compose.yml) :

```yaml
services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    env_file: .env
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - backend
    # Pas de "ports" : MySQL n'est pas publie sur l'hote

  wordpress:
    build: .
    image: wp-custom
    restart: unless-stopped
    env_file: .env
    mem_limit: 512m
    depends_on:
      - db
    ports:
      - "3000:80"
    volumes:
      - wp-data:/var/www/html
    networks:
      - backend

  phpmyadmin:
    image: phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: db
    depends_on:
      - db
    ports:
      - "8081:80"
    networks:
      - backend

volumes:
  db-data:
    external: true
  wp-data:
    external: true

networks:
  backend:
```

Choix techniques :
- **`db` sans `ports`** : MySQL n'est joignable que depuis le réseau interne `backend`, ce qui réduit la surface d'attaque
- **`build: .`** : WordPress est construit depuis le Dockerfile du niveau 2 (Health Check inclus)
- **`mem_limit` et `restart`** : on retrouve la limite de 512 Mo et la restart policy du niveau 2
- **phpMyAdmin** se connecte à la base par le nom `db` (`PMA_HOST`)
- **`external: true`** : réutilisation des volumes existants, pour garder le site et l'article

![docker-compose.yml](captures/24-docker-compose-yml.png)

### Étape 17 : installer le plugin Compose

```bash
docker compose version
```

Erreur `unknown command: docker compose` (voir [erreur E5](#e5--docker-unknown-command-docker-compose)).

![Erreur compose](captures/25a-erreur-compose.png)

```bash
brew install docker-compose
mkdir -p ~/.docker/cli-plugins
ln -sfn $(brew --prefix)/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose
docker compose version
```

`Docker Compose version 5.8.1`

![Compose installé](captures/26-install-compose.png)

### Étape 18 : lancer la stack

```bash
docker compose up -d
```

Une seule commande : téléchargement de `phpmyadmin`, création du réseau `tp-docker_backend`, démarrage des 3 conteneurs.

![compose up](captures/27a-compose-up.png)

```bash
docker compose ps
```

| Service | Image | Statut | Ports |
|---|---|---|---|
| `db` | `mysql:8.4` | Up | `3306/tcp, 33060/tcp` (**non publié**) |
| `phpmyadmin` | `phpmyadmin` | Up | `0.0.0.0:8081->80/tcp` |
| `wordpress` | `wp-custom` | Up **(healthy)** | `0.0.0.0:3000->80/tcp` |

![compose ps](captures/27b-compose-ps.png)

### Étape 19 : vérifier WordPress et phpMyAdmin

Sur `http://localhost:3000`, l'article est toujours présent.

![Article avec Compose](captures/28a-article-compose.png)

Sur `http://localhost:8081` (utilisateur `wp`), phpMyAdmin affiche « Serveur : db ». Dans la table `wordpress.wp_posts`, l'article apparaît à la ligne **ID 5** avec le statut `publish` (la ligne ID 7 en `inherit` est une révision automatique de WordPress).

![phpMyAdmin wp_posts](captures/28b-phpmyadmin-wp-posts.png)

### Étape 20 : arrêter la stack

```bash
docker compose down
docker compose ps
docker volume ls
```

`down` arrête et supprime les 3 conteneurs **et** le réseau `tp-docker_backend`. Les volumes ne sont pas supprimés (il faudrait `docker compose down -v` pour ça), donc les données restent disponibles pour le prochain `up`.

![compose down](captures/29-compose-down.png)

> Ce qui demandait une dizaine de commandes `docker run` au niveau 1 tient en un fichier et une commande avec Compose.

---

## Erreurs rencontrées et corrections

### E1 : `docker: command not found`

- **Commande** : `docker --version` sur le Terminal du Mac
- **Cause** : Docker avait été installé dans une VM Ubuntu. Ce qui est installé dans une VM n'existe pas sur le système hôte.
- **Correction** : installation de Colima et du client Docker sur macOS avec `brew install colima docker`, puis `colima start`.
- **Capture** : [01-verif-docker-git.png](captures/01-verif-docker-git.png)

### E2 : faute de frappe `dokcer`

- **Commande** : `dokcer --version` → `command not found: dokcer`
- **Cause** : erreur de saisie, le shell ne connaît pas de commande `dokcer`.
- **Correction** : retaper `docker`. Réflexe retenu : relire la commande quand le shell dit `command not found`.
- **Capture** : [01-verif-docker-git.png](captures/01-verif-docker-git.png)

### E3 : vérification faite sur un onglet obsolète

- **Situation** : après la relance des conteneurs, la première capture de vérification montrait l'ancien onglet de l'éditeur, resté ouvert depuis avant la suppression, et le menu Favoris de Safari cachait la page.
- **Cause** : une page déjà chargée ne prouve rien, elle affiche ce que le navigateur avait gardé, pas ce que renvoient les nouveaux conteneurs.
- **Correction** : recharger la page (ou ouvrir un nouvel onglet sur `localhost:3000`) pour interroger réellement les nouveaux conteneurs.

### E4 : `.env` créé dans le mauvais dossier

- **Situation** : l'invite affichait `~ %` au moment du `cat > .env`, le fichier a donc été créé dans le dossier personnel au lieu de `~/tp-docker`.
- **Cause** : la commande `mkdir ~/tp-docker && cd ~/tp-docker` n'avait pas été exécutée.
- **Correction** : `mkdir -p ~/tp-docker`, `mv ~/.env ~/tp-docker/`, `cd ~/tp-docker`. Réflexe retenu : vérifier le dossier courant dans l'invite (ou avec `pwd`) avant de créer des fichiers, car `--env-file .env` et `docker build .` utilisent des chemins relatifs.
- **Captures** : [15-env.png](captures/15-env.png), [15b-env-deplace.png](captures/15b-env-deplace.png)

### E5 : `docker: unknown command: docker compose`

- **Commande** : `docker compose version`
- **Cause** : la formule Homebrew `docker` n'installe que le client de base. Le plugin Compose est normalement livré avec Docker Desktop, qui n'est pas utilisé ici.
- **Correction** : `brew install docker-compose`, puis un lien symbolique du binaire dans `~/.docker/cli-plugins/`, le dossier où Docker cherche ses plugins.
- **Captures** : [25a-erreur-compose.png](captures/25a-erreur-compose.png), [26-install-compose.png](captures/26-install-compose.png)

---

## Récapitulatif des commandes

| Commande | Rôle |
|---|---|
| `colima start` | démarre le moteur Docker sur macOS |
| `docker run hello-world` | vérifie que Docker fonctionne |
| `docker network create wp-net` | crée un réseau bridge dédié |
| `docker volume create <nom>` | crée un volume nommé |
| `docker run -d --name ... --network ... -v ... -p ...` | crée et démarre un conteneur |
| `docker ps` / `docker ps -a` | liste les conteneurs actifs / tous les conteneurs |
| `docker stop` / `docker rm` | arrête / supprime un conteneur |
| `docker build -t wp-custom .` | construit une image depuis le Dockerfile |
| `docker images` | liste les images |
| `docker stats --no-stream` | consommation de ressources d'un conteneur |
| `docker inspect --format ...` | lit un paramètre précis d'un conteneur |
| `docker network inspect wp-net` | détaille un réseau et ses conteneurs |
| `docker compose up -d` / `down` | lance / arrête toute la stack |
| `docker compose ps` | état des services de la stack |

---

## Ce que j'ai retenu

- **Image et conteneur** : l'image est le moule (lecture seule), le conteneur est une instance jetable. On peut supprimer et recréer un conteneur sans rien perdre, tant que les données sont dans un volume.
- **Volumes** : c'est grâce à `db-data` et `wp-data` que l'article a survécu à trois suppressions de conteneurs (niveau 1, niveau 2, passage à Compose).
- **Réseau** : sur un réseau dédié, les conteneurs se trouvent par leur nom grâce au DNS interne. Ne pas publier le port de MySQL limite l'exposition de la base.
- **Qualité et sécurité** : tags d'image fixes quand c'est possible, mots de passe dans un `.env` exclu de Git, Health Check, limite mémoire et restart policy pour une stack plus robuste.
- **Piste d'amélioration** : l'image `wordpress` est utilisée avec le tag `latest`. En production, il faudrait fixer une version précise (comme pour `mysql:8.4`) pour des déploiements reproductibles.
