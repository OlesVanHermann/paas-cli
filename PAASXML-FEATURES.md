# Fonctionnalités du paas.xml — disponibles et prévues

État au 2026-12-17 : plateforme v2.122.1, CLI 2.122.1, catalogue de production du même jour. « Disponible » veut dire
accepté par `paas config plan` ; « prouvé » veut dire en service depuis un exemple de cette bibliothèque. La
liste de toutes les clés, avec leur statut, est dans [PAASXML-REFERENCE.md](PAASXML-REFERENCE.md) : depuis v2.38.4, chaque statut y est
mesuré recette par recette (npm, pnpm, Yarn, PHP, Python, Python fermé, Ruby, Go, Go + npm, Go + Yarn, Dockerfile) sur un exemple minimal, et un test
généré avec la référence refait chaque mesure. La marche à suivre est dans [PAASXML-GUIDE.md](PAASXML-GUIDE.md) ; les règles de sécurité dans
[PAASXML-SECURITE.md](PAASXML-SECURITE.md).

## 1. En bref

Un `paas.xml` décrit une application sans toucher à son logiciel : il s'ajoute à l'arbre amont tel quel. Il
choisit une recette technique publiée (runtime et version), réserve les services, déclare le processus web,
les volumes, les variables, les secrets et le cycle de vie natif (installation, montée de version, comptes,
contrôles).

| | Disponible | Pas encore (identifiant de la feuille de route) |
|---|---|---|
| Runtimes | PHP 8.4 ; Node 24 (npm, workspaces, pnpm, yarn), Node 22 (pnpm avec workspaces, npm, Yarn classique et berry, v2.74.53) et Node 16 (npm, Yarn classique, sans support de l'éditeur : avertissement du plan, v2.72.0) ; Go 1.26 et 1.27 ; Python 3.12 et 3.14, fermeture Python + Node ; Ruby 3.4 ; Dockerfile (`build.runtime` `dockerfile`, v2.34.0), à la racine du dépôt ou dessous avec son contexte et son étape cible (`build.dockerfile`, v2.56.0), sur l'outillage, les images des recettes publiées et les bases tierces de la liste publiée (`paas builds bases`) ; profils N3 nommés par un `paas.xml` (v2.56.0) ; statique (se planifie, jamais prouvé) | JVM (N1.JVM), Elixir (N1.ELIXIR), Rust (N1.RUST), .NET (N1.DOTNET), plusieurs conteneurs (N1.COMPOSE), autres versions majeures (N1.VERSIONS) |
| Build | Budgets de temps publiés par étape (v2.38.0) et `build.resources.timeout_seconds` ; budgets de lecture de l'arbre `source.limits`, fichiers laissés de côté `source.ignore`, fichiers inertes admis par empreinte `source.pinned` (v2.37.0) ; app rangée dans un sous-répertoire d'un monorepo, `source.root` (v2.39.0) ; dossiers laissés de côté entiers `source.ignore_directories`, sous-modules Git `source.gitlinks`, arbres jusqu'à 100 000 fichiers (v2.56.0) ; verrous npm, Yarn et pnpm lus comme leur gestionnaire ; gems Ruby et frontaux npm de PHP et Ruby installés hors réseau (v2.56.0) ; ressources que le build télécharge, déclarées (`assets`) et servies hors réseau par un miroir local en pnpm et à l'installation Composer des greffons PHP, scripts d'installation déclarés en pnpm (`build.node.install_scripts`), paquets Node au binaire posé par leur script refusés au plan sauf déclaration (`build.node.native_unused`) (v2.72.0) | `build.resources` `cpu`, `memory` et les clés de tas ou de parallélisme (refusées chacune avec sa raison) |
| Services | PostgreSQL 16 (avec PostGIS 3.6, v2.59.0) et 17 (v2.79.4), MySQL 8.4, MariaDB 11.8, Redis 7.4, MongoDB 8.0, Meilisearch 1.46 (Node et Go, v2.58.1), OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (Node et Go, v2.60.0), memcached 1.6 par son relais (v2.79.4), inférence (Ollama 0.40 sur le processeur, le modèle déclaré, v2.79.5), ces cinq-là aussi en PHP (v2.61.0) et en Python (v2.62.0), SMTP en capture ; base dédiée, TLS vérifié ; un service de chaque réservation par app, jusqu'à huit en PHP (v2.61.0) et en Python (v2.62.0), neuf en Node et Go (v2.61.0 ; trois depuis v2.52.0) ; volume de 1, 2, 5, 10 ou 20 Gi déclaré pour les services que la plateforme décrit (v2.61.0) ; extensions de l'image PostgreSQL publiée, bases MySQL et MariaDB nommées, droit de créer des bases `app_*`, réglage `log_bin_trust_function_creators` (v2.52.0) ; relais MySQL en boucle locale (`local_endpoint`) en PHP, Node et Go (v2.37.0), tunnel Redis en Node et Go (v2.52.0), tunnel Meilisearch (v2.58.1), tunnels OpenSearch, RabbitMQ, S3 et LDAP (v2.60.0), tunnels Redis, Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP en PHP (v2.61.0), tunnels Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP en Python (v2.62.0) | PostgreSQL 17 (N2.PGEXT) ; Valkey, memcached, ClickHouse, InfluxDB ; Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP en Ruby ; MySQL et MariaDB en Ruby ; envoi réel de courrier (N2.SMTP), IMAP ; réplicas, sauvegarde et PITR (N2.OPTIONS) |
| Processus | Un processus web ; en Node, PHP et Go, workers et crons dans leurs propres pods et un processus release avant chaque déploiement (v2.56.0), une app Go sans processus web (depuis v2.57.0), faite seulement de crons comprise (v2.57.1), et une app Node en npm ou pnpm (v2.73.11 ; en Yarn quand ses lignes publieront les profils `worker` et `job`) ; workers et crons par intervalle dans le conteneur du web, dans toutes les recettes (v2.56.0 ; en Python fermé et Ruby, jusqu'à 7 workers) ; une réplique ; un job (`processes`, type `job`, v2.76.1) : une commande déclarée que le client lance par son nom (`paas run --process <nom>`, `paas-apps run <nom>`), dans un Job ponctuel de l'image servie, avec ses variables, ses services et ses volumes, sa commande et son délai (30 à 3600 secondes, 3600 par défaut) ceux de la release servie ; jamais lancé par la plateforme | processus séparés avec un cycle de vie ; image propre d'un processus (N1.COMPOSE) ; plusieurs réplicas (N0.SCALE) ; stratégies de déploiement (N0.DEPLOY) |
| Stockage | Volumes rwo et rwx, liens (Node et Go depuis v2.56.0), copies initiales ; chemins inscriptibles `storage.writable` en PHP (v2.56.0) | `storage.private` (refusé par la projection, mesuré le 2026-10-15), tmpfs, stockage éphémère, rwx prouvé (N0.STORAGE) |
| Réseau | HTTPS, websockets, 100 Mo par requête ; liens déclarés entre apps `network.linked_services` (v2.30.0, effectifs quand l'isolation entre apps sera activée) ; tous les chemins du nom court, `/login` compris, vont à l'app (v2.38.1) ; mot de passe demandé par la bordure avant toute requête (`edge.access.basic_auth_secret`, v2.56.0) | Ports TCP (N0.TCP), règles de sortie et IPv6 (N0.NET), domaines (N0.DOMAINS), autres réglages d'entrée par app (N0.EDGE) |
| Sécurité | Une seule politique pour l'image servie (v2.36.0) : porte CVE, politique déclarée dans le `paas.xml` (`security.cve_exceptions` une par une, toute sévérité, ou `security.block_on` `critical` ou `none`), porte des constats de secrets avec `security.secret_exceptions` ; exceptions de l'opérateur (HIGH) ; secrets scellés | `security.sbom`, `security.require_mfa_for_console` |

## 2. Runtimes et recettes publiées (N1)

Un `paas.xml` doit nommer `build.recipe` et `build.catalogue`, et vérifier `build.runtime` : `php`, `node`,
`python`, `go`, `ruby` ou `static`. Le tableau donne les recettes de l'instantané du catalogue de production,
avec pour chacune le dernier catalogue qui la contient (instantané du 2026-10-26, v2.61.2, 112 recettes). Tout catalogue qui contient la recette convient ; un
exemple garde celui de sa preuve. Liste à jour : `paas environments:catalogue-store`.

| Famille | Recette | Version | Distribution | Profils | Dernier catalogue | Statut |
|---|---|---|---|---|---|---|
| COMPOSITION | `node-python-asgi-worker-v1` | CPython3.12.14+Node24.20.0 | debian12-glibc2.36 | web | `2026.09.07.composition.1` | publiée ; composition N3, non mesurée depuis un paas.xml |
| COMPOSITION | `node-python-asgi-worker-v2` | CPython3.12.14+Node24.20.0 | wolfi-glibc2.44 | web | `2026.09.27.composition.5` | publiée ; composition N3, non mesurée depuis un paas.xml |
| ELIXIR | `elixir119-otp27-npm-v1` | 1.19.5 | wolfi-glibc2.44 | web | `2026.09.18.elixir.1` | publiée ; `build.elixir` non raccordé (N1.ELIXIR) |
| GO | `go-1.26.8-node24-pnpm-v1` | 1.26.8 | debian12-glibc2.36 | web | `2026.09.13.go.2` | publiée ; aucun exemple ne l’utilise encore |
| GO | `go-1.26.8-static-v1` | 1.26.8 | debian12-glibc2.36 | web | `2026.09.13.go.2` | publiée ; aucun exemple ne l’utilise encore |
| GO | `go-1.26.9-cgo-v9` | 1.26.9 | wolfi-glibc2.44 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-git-v7` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-npm-cgo-v10` | 1.26.9 | wolfi-glibc2.44 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-npm-git-v8` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-npm-v5` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-pnpm-cgo-v11` | 1.26.9 | wolfi-glibc2.44 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-pnpm-git-v3` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-pnpm-v2` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.9-node24-yarn-v6` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9 pour les modules qui refusent Go 1.27 ; frontend Yarn classique ou berry 3 et 4) |
| GO | `go-1.26.9-static-v2` | 1.26.9 | debian12-glibc2.36 | web | `2026.10.19.go126.2` | publiée en v2.50.0 (Go 1.26.9, mêmes variantes que la ligne 1.27) |
| GO | `go-1.26.10-cgo-v9` | 1.26.10 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-git-v7` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-npm-cgo-v10` | 1.26.10 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-npm-git-v8` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-npm-v5` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-pnpm-cgo-v11` | 1.26.10 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-pnpm-git-v3` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-pnpm-v2` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-node24-yarn-v6` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.26.10-static-v2` | 1.26.10 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go126.3` | publiée en v2.57.0 (Go 1.26.10, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.1-node24-npm-native-v4` | 1.27.1 | debian12-glibc2.36 | web | `2026.09.13.go.2` | publiée ; aucun exemple ne l’utilise encore |
| GO | `go-1.27.1-node24-npm-v5` | 1.27.1 | debian12-glibc2.36 | web | `2026.10.16.go.8` | prouvée : filebrowser (2026.10.06.go.5) |
| GO | `go-1.27.1-node24-pnpm-git-v3` | 1.27.1 | debian12-glibc2.36 | web | `2026.10.16.go.8` | publiée ; aucun exemple ne l’utilise encore |
| GO | `go-1.27.1-node24-pnpm-v2` | 1.27.1 | debian12-glibc2.36 | web | `2026.10.16.go.8` | prouvée : autobrr (2026.10.15.go.7, frontend pnpm 11.24.0 dans `web/`), memos (2026.10.16.go.8, frontend pnpm 11.28.2 dans `web/`) |
| GO | `go-1.27.1-node24-yarn-v6` | 1.27.1 | debian12-glibc2.36 | web | `2026.10.16.go.8` | prouvée : listmonk (2026.10.07.go.6) |
| GO | `go-1.27.1-static-v2` | 1.27.1 | debian12-glibc2.36 | web | `2026.10.16.go.8` | publiée ; aucun exemple ne l’utilise encore |
| GO | `go-1.27.2-cgo-v9` | 1.27.2 | wolfi-glibc2.44 | web | `2026.10.19.go.10` | publiée en v2.44.0 (cgo sans frontend, runtime glibc 2.44 (Wolfi)) |
| GO | `go-1.27.2-git-v7` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | prouvée : gogs 0.14.3 (git dans l'image, MySQL) (2026.10.16.go.9) |
| GO | `go-1.27.2-node24-npm-cgo-v10` | 1.27.2 | wolfi-glibc2.44 | web | `2026.10.19.go.10` | prouvée : navidrome 0.64.2 (étiquettes netgo et sqlite_fts5, Makefile laissé de côté) (2026.10.16.go.9) |
| GO | `go-1.27.2-node24-npm-git-v8` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | publiée en v2.44.0 (frontend npm, runtime Wolfi avec git) |
| GO | `go-1.27.2-node24-npm-v5` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | prouvée : plik 1.4.2 (vendor/ verify), fathom 1.3.1 (gulp, packr2), readeck 0.23.4 (templ, documentation) (2026.10.16.go.9) |
| GO | `go-1.27.2-node24-pnpm-cgo-v11` | 1.27.2 | wolfi-glibc2.44 | web | `2026.10.19.go.10` | prouvée : vikunja 2.7.0 (frontend pnpm, SQLite par cgo) (2026.10.16.go.9) |
| GO | `go-1.27.2-node24-pnpm-git-v3` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | publiée en v2.44.0 (frontend pnpm, runtime Wolfi avec git) |
| GO | `go-1.27.2-node24-pnpm-v2` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | publiée en v2.44.0 (frontend pnpm) |
| GO | `go-1.27.2-node24-yarn-v6` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | publiée en v2.44.0 (frontend Yarn classic) |
| GO | `go-1.27.2-static-v2` | 1.27.2 | debian12-glibc2.36 | web | `2026.10.19.go.10` | publiée en v2.44.0 (exécutable statique) |
| GO | `go-1.27.3-cgo-v9` | 1.27.3 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-git-v7` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-npm-cgo-v10` | 1.27.3 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-npm-git-v8` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-npm-v5` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-pnpm-cgo-v11` | 1.27.3 | wolfi-glibc2.44 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-pnpm-git-v3` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-pnpm-v2` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-node24-yarn-v6` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| GO | `go-1.27.3-static-v2` | 1.27.3 | debian12-glibc2.36 | web, worker, job | `2026.10.25.go.11` | publiée en v2.57.0 (Go 1.27.3, profils web, worker et job, images d'exécution révisées) |
| JVM | `jvm25-clojure-bun-v1` | 25.0.4+7 | ubuntu22.04-glibc2.35 | web | `2026.09.16.jvm.2` | publiée ; `build.jvm` non raccordé (N1.JVM) |
| NODE | `node-16.20.2-npm-source-v2` | 16.20.2 | debian12-glibc2.36 | web,worker,job | `2026.11.01.node-npm-16.1` | publiée en v2.72.0 (npm 11.19.0, verrou source ; Node 16 sans support de l'éditeur depuis le 11/09/2023, avertissement du plan ; npm tourne sur Node 22, les scripts du projet sur Node 16) |
| NODE | `node-16.20.2-yarn-classic-v1` | 16.20.2 | debian12-glibc2.36 | web | `2026.11.01.node-yarn-16.1` | publiée en v2.72.0 (Yarn classique 1.22.22 ; Node 16 sans support de l'éditeur, avertissement du plan) |
| NODE | `node-22.23.2-pnpm-minimal-v1` | 22.23.2 | debian12-glibc2.36 | web,worker,job | `2026.09.13.go.2` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-22.23.4-npm-source-v2` | 22.23.4 | debian12-glibc2.36 | web,worker,job | `2026.11.01.node-npm-22.1` | publiée en v2.72.0 (npm 11.19.0, verrou source) |
| NODE | `node-22.23.4-yarn-classic-v1` | 22.23.4 | debian12-glibc2.36 | web | `2026.11.01.node-yarn-22.1` | publiée en v2.72.0 (Yarn classique 1.22.22) |
| NODE | `node-24.20.0-bookworm-minimal-v5` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-bookworm-v1` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-bookworm-v2` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-bookworm-v3` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-bookworm-v4` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-npm-source-v2` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.16.node.5` | prouvée : cryptpad (2026.09.16.node.5), nightscout (2026.09.16.node.5) |
| NODE | `node-24.20.0-npm-workspace-v1` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.13.node.4` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-pnpm-workspace-v2` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.10.19.node.9` | prouvée : etherpad (2026.10.05.node.6), ghost (2026.10.07.node.7), t0400 (2026.10.15.node.8, pnpm 10.28.0 servi par 10.34.6) |
| NODE | `node-24.20.0-pnpm-workspace-v3` | 24.20.0 | debian12-glibc2.36 | web,worker,job | `2026.09.13.go.2` | publiée ; aucun exemple ne l’utilise encore |
| NODE | `node-24.20.0-yarn-berry-v1` | 24.20.0 | debian12-glibc2.36 | web | `2026.10.19.node-yarn.3` | publiée en v2.50.0 (Yarn berry 3.2.1 à 4.18.1, installé hors ligne depuis un miroir ; preuves locales hedgedoc, facilmap, medusajs) |
| NODE | `node-24.20.0-yarn-classic-v1` | 24.20.0 | debian12-glibc2.36 | web | `2026.10.19.node-yarn.3` | prouvée en v2.46.1 : t0461 (application de recette, PostgreSQL en TLS, installation HTTP, comptes) ; Wiki.js 2.5.315 se construit et lance son cycle de vie, puis s'arrête sur son correctif patch-package (extract-files), que la plateforme n'applique pas encore (section 6) |
| NODE | `node24-pnpm11-python312-closure-v1` | 24.20.0 | wolfi-glibc2.44 | web | `2026.09.18.node-python.1` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-cache-v5` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-calendar-v6` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-iconv-v7` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-imagick-v8` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-pdo-v2` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-pdo-xml-v3` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-sqlite-intl-v4` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.25-apache-alpine-v1` | 8.4.25 | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PHP | `php-8.4.26-apache-alpine-cache-v5` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée : flarum (2026.10.04.php.20), piwigo (2026.10.07.php.21) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-calendar-v6` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-full-pear-v11` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; full-v10 avec PEAR (`PEAR.php` dans le chemin d’inclusion) ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-full-v10` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-full-sqlite3-v12` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée : Wallos 5.8.3 (classe SQLite3, base créée sur le volume, connexion servie) (2026.10.16.php.24) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-full-tidy-v13` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l'utilise encore (wallabag) (2026.10.16.php.24) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-full-imap-v14` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée au build : Agorakit 1.11 (ddeboer/imap exige ext-imap ; Composer installe, extension chargée) (2026.10.16.php.24) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-iconv-v7` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée : bookstack (2026.10.04.php.20), dokuwiki (2026.10.04.php.20), drupal (2026.10.04.php.20), joomla (2026.10.04.php.20), opencart (2026.10.04.php.20), suitecrm (2026.10.07.php.21), woocommerce (2026.10.04.php.20), wordpress (2026.10.04.php.20) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-imagick-calendar-v9` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée (2026.10.07.php.21) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-imagick-v8` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée : nextcloud (2026.10.07.php.21), typo3 (2026.10.07.php.21) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-pdo-v2` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-pdo-xml-v3` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-sqlite-intl-v4` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | prouvée : freshrss (2026.10.04.php.20), kanboard (2026.10.04.php.20) ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.26-apache-alpine-v1` | 8.4.26 | alpine3.24-musl | web | `2026.10.18.php.25` | publiée ; aucun exemple ne l’utilise encore ; refusée par la porte CVE par défaut (`CVE-2026-109618`, CRITICAL, php84 8.4.26) : prendre la 8.4.27 |
| PHP | `php-8.4.27-apache-alpine-cache-v5` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-calendar-v6` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-full-pear-v11` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-full-v10` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | prouvée : services-recette 1.0.0 (sept services, un de chaque réservation, OpenSearch sur 10 Gi) (2026.10.26.php.26) ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-full-sqlite3-v12` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-full-tidy-v13` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-full-imap-v14` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-iconv-v7` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-imagick-calendar-v9` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-imagick-v8` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-pdo-v2` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-pdo-xml-v3` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-sqlite-intl-v4` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PHP | `php-8.4.27-apache-alpine-v1` | 8.4.27 | alpine3.24-musl | web | `2026.10.26.php.26` | publiée ; aucun exemple ne l’utilise encore ; révision de sécurité de la 8.4.26 (PHP 8.4.27, v2.61.2) |
| PYTHON | `python-3.12.14-bookworm-v1` | 3.12.14 | debian12-glibc2.36 | web,worker,job | `2026.09.24.python.1` | publiée ; aucun exemple ne l’utilise encore |
| PYTHON | `python-3.12.14-wolfi-v1` | 3.12.14 | wolfi-glibc2.44 | web,worker,job | `2026.09.24.python.1` | publiée ; aucun exemple ne l’utilise encore |
| PYTHON | `python-3.14.7-bookworm-v1` | 3.14.7 | debian12-glibc2.36 | web,worker,job | `2026.09.27.php.18` | publiée ; aucun exemple ne l’utilise encore |
| PYTHON | `python-3.14.7-wolfi-v1` | 3.14.7 | wolfi-glibc2.44 | web,worker,job | `2026.09.24.python.1` | publiée ; aucun exemple ne l’utilise encore |
| PYTHON | `python-3.14.8-wolfi-v1` | 3.14.8 | wolfi-glibc2.44 | web,worker,job | `2026.10.12.python.1` | publiée (v2.34.0) ; images composées par la plateforme, mesurées 0 CRITICAL / 0 HIGH ; aucun exemple ne l’utilise encore |
| PYTHON | `python314-node24-closure-v1` | 3.14.7 | wolfi-glibc2.44 | web | `2026.10.03.python.1` | prouvée : erpnext (2026.10.03.python.1) |
| PYTHON | `seafile13-native-closure-v1` | 3.12.14 | wolfi-glibc2.44 | web | `2026.09.22.native.1` | publiée ; recette native propre à une app (N3), hors doctrine |
| RUBY | `ruby34-bundler-offline-v2` | 3.4.11 | wolfi-glibc2.44 | web | `2026.10.25.ruby.7` | publiée ; Ruby 3.4.11 depuis v2.57.0 (3.4.10 jusqu'au catalogue 2026.09.18.ruby.2) ; aucun exemple ne l’utilise encore |
| RUBY | `ruby34-pnpm-offline-v1` | 3.4.11 | wolfi-glibc2.44 | web | `2026.10.25.ruby.9` | prouvée : discourse (2026.09.30.ruby.3, Ruby 3.4.10) ; Ruby 3.4.11 depuis v2.57.0 (pnpm 10.34.6, et 10.34.5 par 2026.10.25.ruby.8) |
| STATIC | `static-nginx-1.30.4-alpine3.24-v1` | HTML5-CSS-JavaScript-static | alpine3.24-musl | web | `2026.09.27.php.18` | publiée ; refusée par la porte CVE par défaut depuis le 2026-10-15 (`CVE-2026-103111`, HIGH, pcre2 de l'image nginx) : prendre la 1.30.6 |
| STATIC | `static-nginx-1.30.6-alpine3.24-v1` | HTML5-CSS-JavaScript-static | alpine3.24-musl | web | `2026.10.15.static.1` | prouvée (v2.39.3) : site de test construit et servi, 0 CRITICAL / 0 HIGH ; ligne de catalogue `static`, build et tests sur l'image Python Wolfi de la plateforme |

Extensions des recettes PHP 8.4.26 et de leurs révisions 8.4.27 (`php-8.4.27-apache-alpine-…`, les mêmes, catalogue `2026.10.26.php.26`) ; `build.php.extensions` doit correspondre exactement à la recette :

| Recette | Extensions |
|---|---|
| `php-8.4.26-apache-alpine-cache-v5` | apcu, ctype, gmp, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, posix, simplexml, sodium, tokenizer, xmlreader, xmlwriter |
| `php-8.4.26-apache-alpine-calendar-v6` | apcu, calendar, ctype, gmp, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, posix, simplexml, sodium, tokenizer, xmlreader, xmlwriter |
| `php-8.4.26-apache-alpine-full-pear-v11` | les extensions de full-v10, plus les classes de base PEAR (paquet système `pear`, hors `build.php.extensions`) |
| `php-8.4.26-apache-alpine-full-v10` | apcu, bcmath, bz2, calendar, ctype, exif, ftp, gettext, gmp, iconv, igbinary, imagick, intl, ldap, memcached, msgpack, opcache, pcntl, pdo_mysql, pdo_pgsql, pdo_sqlite, pgsql, posix, redis, simplexml, soap, sockets, sodium, tokenizer, xmlreader, xmlwriter, xsl |
| `php-8.4.26-apache-alpine-iconv-v7` | apcu, ctype, gmp, iconv, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, posix, simplexml, sodium, tokenizer, xmlreader, xmlwriter |
| `php-8.4.26-apache-alpine-imagick-calendar-v9` | apcu, calendar, ctype, gmp, iconv, imagick, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, posix, simplexml, sodium, tokenizer, xmlreader, xmlwriter |
| `php-8.4.26-apache-alpine-imagick-v8` | apcu, ctype, gmp, iconv, imagick, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, posix, simplexml, sodium, tokenizer, xmlreader, xmlwriter |
| `php-8.4.26-apache-alpine-pdo-v2` | pdo_mysql, tokenizer |
| `php-8.4.26-apache-alpine-pdo-xml-v3` | ctype, pdo_mysql, simplexml, tokenizer |
| `php-8.4.26-apache-alpine-sqlite-intl-v4` | ctype, gmp, intl, opcache, pcntl, pdo_mysql, pdo_sqlite, simplexml, tokenizer, xmlreader |
| `php-8.4.26-apache-alpine-v1` | aucune (PHP de base) |

## 3. Services (N2)

Chaque service est une instance dédiée à l'app, réservée avant le build, sous TLS vérifié. Son adresse et
ses identifiants sont liés par la plateforme au démarrage. Depuis la v2.27.0, une base n'accepte que les pods
de son app.

| Runtime (recette) | Services acceptés | Combien |
|---|---|---|
| PHP | PostgreSQL 16, MySQL 8.4, MariaDB 11.8, Redis 7.4, Meilisearch 1.46, OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (v2.52.0 : tous sauf MySQL ; v2.61.0 : Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP) | jusqu'à 8, un de chaque réservation : PostgreSQL ; MySQL ou MariaDB ; Redis ; Meilisearch ; OpenSearch ; RabbitMQ ; S3 ; LDAP (v2.61.0 ; 3 depuis v2.52.0) |
| Node (npm, pnpm, Yarn) | PostgreSQL 16, MySQL 8.4, MariaDB 11.8, Redis 7.4, MongoDB 8.0, Meilisearch 1.46, OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (v2.52.0 : MariaDB et Redis ; v2.58.1 : Meilisearch ; v2.60.0 : OpenSearch, RabbitMQ, S3 et LDAP) ; SMTP en capture | jusqu'à 9, un de chaque réservation, plus la capture SMTP (v2.61.0 ; 3 depuis v2.52.0) |
| Go | PostgreSQL 16, MySQL 8.4, MariaDB 11.8, Redis 7.4, MongoDB 8.0, Meilisearch 1.46, OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (v2.52.0 : MariaDB et Redis ; v2.58.1 : Meilisearch ; v2.60.0 : OpenSearch, RabbitMQ, S3 et LDAP) ; SMTP en capture | jusqu'à 9, un de chaque réservation, plus la capture SMTP (v2.61.0 ; 3 depuis v2.52.0) |
| Python simple | PostgreSQL 16, MySQL 8.4, MariaDB 11.8, Redis 7.4, Meilisearch 1.46, OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (v2.62.0 : MySQL, Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP) | jusqu'à 8, un de chaque réservation : PostgreSQL ; MySQL ou MariaDB ; Redis ; Meilisearch ; OpenSearch ; RabbitMQ ; S3 ; LDAP (v2.62.0 ; 3 jusque-là) |
| Python fermé (`python314-node24-closure-v1`) | PostgreSQL 16, MySQL 8.4, MariaDB 11.8, Redis 7.4, Meilisearch 1.46, OpenSearch 3.9, RabbitMQ 4.4, S3, annuaire LDAP (OpenLDAP 2.7) (v2.62.0 : MySQL, Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP) | jusqu'à 8, un de chaque réservation : PostgreSQL ; MySQL ou MariaDB ; Redis ; Meilisearch ; OpenSearch ; RabbitMQ ; S3 ; LDAP (v2.62.0 ; 3 jusque-là) |
| Ruby | PostgreSQL 16 avec au moins une extension (v2.52.0 : toute liste de l'image publiée, jusque-là une variante publiée), Redis 7.4 ; SMTP en capture | jusqu'à 3 |

- PostgreSQL avec extensions (v2.52.0) : toute liste des extensions que sert l'image publiée, version `16` :
  `btree_gin`, `cube`, `earthdistance` (avec `cube`), `hstore`, `ltree`, `pg_trgm`, `pgcrypto`, `unaccent`,
  `uuid-ossp`, `vector`, chacune créée à sa version publiée. Jusqu'à v2.51.3, seules deux listes exactes étaient
  admises. PostGIS (v2.59.0, tous les runtimes servis) : une liste qui nomme `postgis` ou `postgis_topology`
  (avec `postgis`) réserve l'image PostGIS de la plateforme (PostgreSQL 16.14, PostGIS 3.6.4 sans raster,
  topologie et tuiles vectorielles, pgvector 0.8.7), 512 Mi, avec les autres extensions de la liste ;
  `postgis_raster` n'est pas servi (`ENV_TECHNICAL_POSTGRES_PROFILE_UNSUPPORTED`).
- MySQL 8.4 et MariaDB 11.8 (v2.52.0 ; PHP, Python simple, Node, Go) : `databases`, sept bases nommées au plus,
  créées avec le service et liées par `MYSQL_DATABASES_JSON` ; `privileges` `CREATE_DATABASE`, l'utilisateur de l'app
  crée les bases dont le nom commence par `app_` et aucune autre ; `options` `log_bin_trust_function_creators` à
  `true`, seul réglage admis (le serveur réservé tourne sans journal binaire : fonctions, procédures et déclencheurs
  de l'app s'y créent).
- Une réservation ne change plus : un push qui retire un service, ou change ses extensions, ses bases ou son
  privilège, est refusé (`N2_EXISTING_RESERVATION_CONFLICT_RETAINED`). Un service ajouté est réservé au push suivant ;
  l'app garde son installation (PHP depuis v2.52.0 ; Node, Go, Python et Ruby depuis v2.52.2).
- Redis : `persistence` `aof` et `eviction` `noeviction` exigés ; liaison `REDIS_URL` (`rediss://`) et `REDIS_SSL_CA`.
  MariaDB se lie par `MYSQL_URL`, comme MySQL.
- Meilisearch (Node et Go, v2.58.1 ; PHP, v2.61.0 ; Python, v2.62.0) : version `1.46.0`, `provider` `dedicated`, `tls` `required`, `storage` (ci-dessous),
  `ca_file` sous un volume ; liaison `MEILI_URL` (`https://`), `MEILI_MASTER_KEY` et `MEILI_SSL_CA` ; les gabarits
  lisent `url`, `host`, `port`, `password` (la clé maîtresse), `ca_file` et `ca` (en Python, pas `ca`). Ruby
  le refuse par son code.
- OpenSearch 3.9, RabbitMQ 4.4, S3 et annuaire LDAP (Node et Go, v2.60.0 ; LDAP admis depuis v2.60.1 ; PHP,
  v2.61.0 ; Python, v2.62.0) :
  `type` `opensearch` (version `3.9.0`), `rabbitmq` (`4.4.0`), `s3` (`4.51`, SeaweedFS) ou `ldap` (`2.7.2`,
  OpenLDAP), `provider` `dedicated`, `tls` `required`, `storage` (ci-dessous), `ca_file` sous un volume.
  Liaison :
  `OPENSEARCH_URL` (`https://`), `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`, `OPENSEARCH_SSL_CA` ;
  `RABBITMQ_URL` (`amqps://` avec l'utilisateur et le mot de passe, hôte virtuel `/`), `RABBITMQ_USERNAME`,
  `RABBITMQ_PASSWORD`, `RABBITMQ_SSL_CA` ; `S3_ENDPOINT` (`https://`), `S3_ACCESS_KEY_ID`,
  `S3_SECRET_ACCESS_KEY`, `S3_SSL_CA`, `S3_REGION` (`us-east-1`), `S3_FORCE_PATH_STYLE` (`true`) ; `LDAP_URL`
  (`ldaps://`), `LDAP_BIND_DN` (`cn=admin,dc=app`), `LDAP_BIND_PASSWORD`, `LDAP_SSL_CA`, `LDAP_BASE_DN`
  (`dc=app`). Les gabarits lisent `url`, `host`, `port`, `user`, `password`, `ca_file` et `ca`. Mémoire
  réservée : OpenSearch 2 Gi, RabbitMQ et S3 512 Mi, LDAP 256 Mi. Ruby les refuse par son code.
- Volume d'un service (Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP depuis v2.61.0 ; PostgreSQL, MySQL, MariaDB, Redis et MongoDB depuis v2.74.52) :
  `storage` `1Gi`, `2Gi`, `5Gi`, `10Gi` ou `20Gi`, réservé à cette taille ; une autre taille est refusée à sa clé
  (`ENV_TECHNICAL_SERVICE_POLICY`). L'agrandissement d'un volume déjà réservé n'est pas encore servi.
- En PHP (v2.61.0), l'entrée lie chaque service que la plateforme décrit comme paas-entry (mêmes variables) et
  le vérifie avant de servir ; un gabarit `services.<nom>.env` qui lit une valeur qu'elle ne fournit pas (la
  base d'un service décrit, l'utilisateur de Meilisearch) est refusé à sa clé
  (`ENV_TECHNICAL_SERVICE_ENV_UNBOUND`).
- En Python (v2.62.0, recettes simple et fermée), l'entrée lie chaque service que la plateforme décrit par
  les mêmes variables et le vérifie avant de lancer l'app, par son propre protocole et avec la seule
  bibliothèque standard : aucun pilote à déclarer pour lui. Son autorité est écrite au `ca_file` après
  celles du système, comme pour PostgreSQL, MySQL et Redis. Les gabarits lisent `url`, `host`, `port`,
  `user` (sauf Meilisearch), `password` et `ca_file` ; `ca` n'est ouvert qu'à PHP et à paas-entry, le PEM
  reste dans la variable `<TYPE>_SSL_CA`. Un gabarit `services.<nom>.env` qui lit une valeur que l'entrée
  ne fournit pas est refusé à sa clé (`ENV_TECHNICAL_SERVICE_ENV_UNBOUND`) ; il lit les valeurs de tout
  service déclaré (jusqu'à v2.61.2, des seuls services liés avant le sien). MySQL 8.4 s'y réserve aussi,
  par sa norme publiée (v2.62.0 ; MariaDB 11.8 seul jusque-là).
- `DATABASE_URL` : avec PostgreSQL et MySQL ou MariaDB, elle nomme PostgreSQL ; `MYSQL_URL` nomme MySQL ou MariaDB
  (v2.52.0 : l'ordre dépendait d'identifiants aléatoires). Le schéma de l'URL est `postgresql://` ; une app qui tire
  son pilote du schéma tel qu'il est écrit et attend `postgres` déclare `DATABASE_URL` vide dans l'env du service pour
  lire ses propres variables.
- En Node et Go, un service exige le cycle de vie du moteur (`lifecycle.state_directory`), `tls=required` et
  `ca_file`, le chemin où écrire l'autorité de certification. En PHP, l'entrée lie et vérifie chaque service avant de
  servir ; avec un cycle de vie, PostgreSQL demande une recette à `pdo_pgsql`.
- `local_endpoint` (v2.37.0) : relais MySQL en boucle locale, en clair côté app et en TLS vérifié vers le serveur,
  pour un client qui ne parle pas TLS ; tunnel Redis en Node et Go depuis v2.52.0, tunnel Meilisearch depuis
  v2.58.1 (`MEILI_URL` vise alors `http://127.0.0.1:<port>`, la clé reste dans `MEILI_MASTER_KEY`), tunnels
  OpenSearch, RabbitMQ, S3 et LDAP depuis v2.60.0 (`OPENSEARCH_URL` et `S3_ENDPOINT` en `http://`, `LDAP_URL` en
  `ldap://`, `RABBITMQ_URL` en `amqp://` avec ses identifiants, sur 127.0.0.1) ; en PHP depuis v2.61.0, tunnels
  Redis, Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP, chacun sur un port à lui ; en Python depuis v2.62.0, tunnels Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP
  (Redis depuis v2.51.0), chacun sur un port à lui, jamais celui du processus web. Les URL injectées
  (`DATABASE_URL` et `MYSQL_URL`, `REDIS_URL`, celle du service décrit) visent alors le relais (en Python,
  `REDIS_URL` garde celle du serveur, le gabarit `services.<nom>.local_url` donne celle du relais) ; sans relais ni URL propre au service, le plan
  avertit (`services.url_without_tls`). MariaDB passe par le relais de MySQL (Node et Go depuis v2.74.17, PHP depuis
  v2.81.41) ; PostgreSQL a le sien dans les recettes que sert paas-entry depuis v2.81.51 (`local_url` en
  `postgres://…` sur 127.0.0.1, sans `sslmode`).
- `services.<nom>.env` : variables par gabarit (`{{services.<nom>.host}}`…), noms en minuscules compris, que l'entrée
  PHP admet aussi depuis v2.38.1.
- SMTP : capture seulement, en Node et Go (en PHP : `ENV_TECHNICAL_SERVICE_OPTION_UNSUPPORTED`). Les messages vont à un
  puits lisible par le cycle de vie (`lifecycle.mail_sink`), utile pour une invitation ou une vérification ; aucun
  courrier ne sort.
- Un service déclaré par un push est réservé avant le build, et n'atteint le pod qu'avec la release qui le déclare :
  depuis v2.38.2, la release en service n'est plus redémarrée avec ses variables avant la nouvelle.
- Base PostgreSQL héritée (v2.49.0) : une app qui en a une (créée par `paas addons`) et déclare PostgreSQL la garde,
  reprise telle quelle avec ses données ; une base à plusieurs instances est refusée par son nom. MySQL, Redis et
  MongoDB hérités restent refusés.
- Options refusées aujourd'hui : `backup`, `plan`, `quota`.
- La matrice complète, avec la raison de chaque refus, est en annexe de [PAASXML-REFERENCE.md](PAASXML-REFERENCE.md).

## 4. Processus, stockage, cycle de vie (N0)

| Domaine | Ce qui est disponible |
|---|---|
| Processus | Un processus `web`, port ≥ 1024, sonde HTTP (`healthcheck`), une réplique. En Node, PHP et Go (v2.56.0) : jusqu'à 8 processus, workers et crons chacun dans son propre pod avec sa commande (`argv`), même image, mêmes variables et services ; un `release` joué une fois dans son pod avant chaque déploiement (son échec l'annule, la version en service reste) ; pas encore à côté d'un cycle de vie (`ENV_PROCESS_LAUNCH_UNSUPPORTED`). Sans web (Node ; Go depuis les catalogues 2026.10.25.go.11 et 2026.10.25.go126.3, v2.57.0) : le premier worker ou cron, sans port ni route, sondé par sa commande (`exec`) ou un port local (`tcp`) ; une app faite seulement de crons (v2.57.1) a sa release prête quand ses CronJobs la portent sur son image, et se lit `scheduled`. Workers et crons par intervalle dans le conteneur du web (`mode` `in-process`), dans toutes les recettes ; en Python fermé et Ruby, un web et jusqu'à 7 workers `in-process`, supervisés ensemble ; arrêt du groupe en 120 s au plus. Un `job` n'est pas encore lancé. |
| Ressources | `resources.cpu`, `memory`, `cpu_limit`, `memory_limit`. Un pod qui demande plus que n'alloue le plus grand nœud est refusé avant le build, au push comme à `paas builds rebuild` (`N0_RESOURCES_LARGER_THAN_NODES`, v2.38.1), avec une demande qui tient. |
| Temps de build | Budgets publiés par étape : prepare 600 s, build 3 600 s, tests 2 100 s, build entier 3 600 s ; `build.resources.timeout_seconds` (60 à 21 600 s) relève prepare et build (v2.38.0) ; `paas config plan` les affiche ; un dépassement nomme l'étape, le budget et la durée. |
| Volumes | Jusqu'à 32, de 1 à 1024 Gio, `rwo` (`local-path`) ou `rwx` (`paas-cephfs`, jamais prouvé). `preserve_on_delete=true` obligatoire ; supprimer l'app garde le volume. Une réplique avec un volume rwo. Un volume réservé déplacé est refusé au gel du plan (`ENV_STORAGE_RESERVED_VOLUME_CHANGED`). |
| Liens et copies | `storage.links` (chemin de l'app vers un volume ; en Node et Go depuis v2.56.0, posé par l'étape de finition, sa cible créée au démarrage), `storage.seeds` (copie initiale `absent-only` ; v2.81.73 : `always`, la destination remplacée par celle de l'image à chaque démarrage, ou `once`, une fois par commit, qui demande `lifecycle.state_directory` ; ce que l'instance écrit dans une telle destination est remplacé, rien hors d'elle n'est touché). En PHP, `storage.writable` (v2.56.0) rend inscriptibles `/app` ou 16 chemins de l'arbre au plus, sans rendre inscriptibles les fichiers de l'image ; rien n'y persiste d'un démarrage à l'autre. `storage.private` n'est pas raccordé (refusé par la projection, mesuré le 2026-10-15) ; la variable de gabarit `{{storage.private}}` existe. |
| Variables | `env` (gabarits `{{…}}` : secrets, services, app), `env_stages`, `files` (rendus au build ou au démarrage). `http_endpoints` : recette npm stable seulement, chaque `target_port` égal au port du process web ; refusé en PHP (`ENV_COMPONENTS_REQUIRE_SEPARATE_QUALIFICATION`). |
| Comptes | `account` et `accounts` : compte d'administration créé par une commande native ou un formulaire, mot de passe par l'entrée standard. PHP : un contrôle `ready` doit lire le compte (`ENV_TECHNICAL_ACCOUNT_CHECK_REQUIRED`). Node npm : avec un service déclaré seulement (moteur de `paas-entry`), comptes supplémentaires par HTTP. |
| Cycle de vie | `install`, `prepare`, `upgrade` (commandes natives, entrée standard jusqu'à 16 Kio) ; en PHP `install_http`, `install_php`, verrou (`lock`) et reprise (`interrupted`) ; en Python fermé `install_python` ; `checks` (SQL en lecture seule), `file_checks`, `http_checks`, `mail_sink`, `start_files`, `init` (script du dépôt avant le serveur). Node npm : sans service, seule `init` est lue ; avec un service, le moteur de `paas-entry` lit `state_directory`, `install`, `upgrade`, `http_checks`, `mail_sink` et les comptes, et refuse `init` (mesuré le 2026-10-15). PHP, Python et Ruby (v2.81.74) : `http_checks` aussi, par leur entrée, à chaque démarrage avant de servir (PHP sur le serveur privé de son installation ; 60 s d'essais, v2.81.75). |
| Entrée HTTPS | Websockets acceptés, 100 Mo par requête, délais de 86 400 s, limite de débit par IP. Hôte de l'app : `apps-<8hex>.runtime.${PAAS_DOMAIN}`. Mot de passe de bordure (v2.56.0) : `edge.access.basic_auth_secret`, voir [PAASXML-SECURITE.md](PAASXML-SECURITE.md). |

## 5. Sécurité

Porte de l'image (0 CRITICAL, 0 HIGH non acceptées), politique CVE déclarée dans le `paas.xml` depuis v2.28.0
(`security.cve_exceptions` une par une, `security.block_on` `critical` ou `none`), exceptions de l'opérateur,
secrets scellés, chaîne de build et réseau : voir [PAASXML-SECURITE.md](PAASXML-SECURITE.md). Depuis v2.36.0, une seule politique
juge l'image servie (le pipeline relaie le verdict de la plateforme), et les constats du détecteur de secrets ont
leur propre porte, soumise à `block_on` : un constat HIGH ou CRITICAL bloque l'image, sauf s'il est accepté un par
un par `security.secret_exceptions` (règle, fichier, échéance, raison).

## 5 bis. Erreurs complètes (`paas.error.v1`, v2.28.0)

Un push, un build ou un déploiement qui échoue donne une erreur complète : l'étape, la cause, les détails et la
marche à suivre (commandes, extraits de `paas.xml` prêts à coller, documentation). La même erreur est servie par
l'API (`error` d'un déploiement, `failure` d'un build, `last_error` d'une app), affichée par la CLI (`paas deploy`,
`paas builds list`, `inspect`, `cve`, `paas apps info`, `paas status`) et par la console : en tête de chaque page de
l'app, dans l'encadré de la release de la page Overview (la cause à côté de « failed ») et sous chaque déploiement de
la page Deploys. Pendant un déploiement, la page se met à jour seule ; un code que la console ne connaît pas encore
est affiché avec tous ses détails, comme dans la CLI.

| Code | Étape | Ce que l'erreur donne |
|---|---|---|
| `plan_refused` | plan | Tous les diagnostics du fichier poussé (code, chemin, message). Depuis v2.29.2, un refus d'un contrôle de l'environnement de build (`ENV_…`) aussi, avec la clé du `paas.xml` qu'il lit et sa règle (section « Codes de refus de l'environnement de build » de `PAASXML-REFERENCE.md`), au lieu du seul code. |
| `build_step_failed`, `build_timed_out` | clone, prepare, build, scan, sign | La tâche et l'étape en échec, la fin du journal durable (`paas builds logs <build>`) ; depuis v2.29.2, le contrôle documenté qui a échoué dans le build, sa clé et sa règle (`details.refusal`). |
| `tests_failed` | test | La commande, son code de sortie, sa durée, l'image de test et la fin du journal (`paas builds test <build>`). |
| `security_scan_blocked` | scan | Chaque faille bloquante (paquet, versions installée et corrigée), la politique, ce qui est accepté, les extraits mode A et mode B. |
| `admission_*` | selon le code | La cause tirée de la preuve du build et la marche à suivre. |
| `rollout_failed` (v2.29.0) | rollout | La release ne reste pas prête, ou sa commande de release échoue : la cause (`oom_killed`, `probe_failed`, `process_exited`, `container_config`, `not_ready`, `unschedulable`, `volume_mount`, `image_pull`, `apply_refused`, `apply_timed_out`), l'état du conteneur, les avertissements, les sondes, la limite mémoire, la fin du journal du conteneur et la modification du `paas.xml` (mémoire doublée, sonde, secret manquant). |
| `database_not_ready` (v2.29.2) | rollout | Le build a réussi, mais une base réservée de l'app (MySQL, PostgreSQL, Redis, MongoDB, Meilisearch, OpenSearch, RabbitMQ, S3, LDAP) n'est pas prête après 120 s : rien n'est déployé. L'état du pod de la base, ses avertissements, la fin de son journal et la marche à suivre (base jamais initialisée : supprimer puis recréer l'app ; base lente : redéployer le même build). |

Depuis v2.31.0, chaque erreur dit qui doit agir : `Cust` quand le `paas.xml` ou le dépôt se corrige, `Paas` quand la
plateforme ne sait pas encore le faire, avec la capacité qui lui manque et la façon dont c'est établi (`paas config
plan` l'affiche aussi, `[Cust]` ou `[Paas]`). Les codes et leur règle sont dans la section « Codes de refus » de
[PAASXML-REFERENCE.md](PAASXML-REFERENCE.md).

## 5 ter. Disponible depuis v2.30.0 (en production le 2026-10-10)

| Sujet | Ce qui change |
|---|---|
| Placement des apps | Comportement de la plateforme, sans clé : chaque pod d'une app (web, autres processus, tâches de release, tâches ponctuelles, tâches planifiées) et chaque build `paas.xml` préfèrent les serveurs qui ne portent pas le control-plane (les nœuds de travail plutôt que le nœud du control-plane). C'est une préférence : un pod qui ne tient sur aucun autre serveur va quand même sur le nœud du control-plane. Un pod qui monte un volume `local-path` reste sur le serveur de ce volume, créé là où le premier pod de l'app a démarré : une app neuve s'installe donc hors du nœud du control-plane, une app existante à volume `local-path` reste où elle est ; une app sans volume ou à volume CephFS suit la préférence à son prochain déploiement. Les bases réservées ne changent pas encore de placement. Prouvé le 2026-10-10 : app neuve emoncms (build sur un nœud de travail, scan, volume, base et pod web sur un autre), reconstruction de ns-cve-304104 (build sur un nœud de travail, son pod web reste sur le nœud du control-plane avec son volume `local-path`). Les 55 caches de build qui retenaient des builds sur le nœud du control-plane ont été supprimés le même jour. |
| `network.linked_services` (N0.NET) | Noms des apps du même tenant que l'app appelle. Accepté par la projection (mesuré sur les dix recettes de la référence) et transmis au control-plane dans le manifeste généré. Il prend effet quand l'isolation entre apps (U1) sera activée : seuls ces liens seront alors admis. `network.ipv6`, `network.dedicated_ip` et `network.egress` restent refusés. |
| Recette npm (N1.NPMENV) | Le script de build tourne sans `NODE_ENV` (comme dans le terminal d'un développeur) après `npm ci --include=dev` : un bundler prend son mode production. L'installation de production et l'image servie gardent `NODE_ENV=production`. Toute app npm le prend à son prochain build. Prouvé sur Nightscout : bundle servi de 1,63 Mo au lieu de 9,28 Mo, aucune requête `/__webpack_hmr` au chargement (Chrome CDP). |
| `paas builds rebuild` | Reconstruit et redéploie le dernier commit poussé de la branche (`--branch`, `main` par défaut), sans commit vide : après des exceptions déclarées ou accordées, ou un correctif de la plateforme. Même requête que `paas deploy --force`. Prouvé en production sur ns-cve-304104. |

```xml
<network>
  <linked_services><item>litellm</item></linked_services>
</network>
```

## 5 quater. Disponible de v2.31.0 à v2.46.2 (en production du 2026-10-11 au 2026-10-16)

| Sujet | Ce qui change |
|---|---|
| Qui doit agir (v2.31.0) | `responsibility` de chaque erreur (`Cust` ou `Paas`, capacité manquante) ; `last_failure` de chaque app ; `paas config plan` marque chaque diagnostic `[Cust]` ou `[Paas]`. Un refus de limite dont le `paas.xml` peut déclarer le budget est côté client et nomme ce budget (v2.37.0). |
| Dockerfile (v2.33.0 à v2.35.0) | Un dépôt avec un `Dockerfile` à la racine, sans `paas.xml`, prend la voie native ; `build.runtime` `dockerfile` le construit depuis un `paas.xml` (tests, processus, sonde, ressources, politique CVE). Bases admises : outillage et images des recettes publiées (`paas builds bases`) ; `paas config plan` avertit quand l'étape finale part d'une image sans preuve de scan. |
| Arbre amont (v2.37.0) | Les verrous npm, Yarn et pnpm sont lus comme leur gestionnaire ; liens internes, `.gitattributes`, `.gitmodules` vendus et `.npmrc` sans effet sont admis ; `source.pinned` admet par empreinte un fichier inerte au nom réservé ; `source.limits` règle les budgets de lecture dans les plafonds (entrées 100 000, octets 4 Gio, manifestes et verrous 16 Mio, fichiers d'une archive 100 000) ; `source.ignore` laisse des fichiers de côté (32 au plus). Le plan joue chaque contrôle de la préparation, avec le même code et le même chemin. |
| PHP (v2.37.0 à v2.38.1) | Frontend précompilé servi tel que livré (`build.php.static_node_modules`, `build.php.development_manifests`) ; `composer.json` sans paquet sans verrou ; liens redéfinis par `storage.links` gardés dans l'export (v2.37.2) ; noms de variables de service en minuscules (v2.38.1). |
| Bases réservées (v2.36.0, v2.37.3) | Arrêtées avec leur app supprimée de façon réversible, volume conservé ; une nouvelle base MySQL va sur un nœud qui garde sa marge AIO ; une base d'un profil antérieur bloquée à l'initialisation reçoit le profil actuel au déploiement suivant. |
| Placement (v2.36.0, v2.38.1) | Un push dont les pods ne tiennent sur aucun nœud est refusé avant le build (`N0_CLUSTER_CAPACITY`) ; un pod plus grand que tout nœud aussi, au push comme à `paas builds rebuild` (`N0_RESOURCES_LARGER_THAN_NODES`). Une release jamais placée n'empêche plus la suivante. |
| Diagnostic (v2.37.4 à v2.38.4) | Une étape HTTP d'installation en échec publie sa requête, le statut, l'attente et le début de la réponse ; une compilation en échec cite les dernières lignes du compilateur ; une étape prepare illisible est rejouée une fois ; la SBOM refusée nomme le composant ; l'acquisition Composer nomme le paquet, l'adresse, le statut et ce que dit la forge, et une source que la forge ne sert plus est côté client (`ENV_COMPOSER_SOURCE_NOT_SERVED`, v2.38.2). La CLI affiche le code et le message de chaque refus de l'API, et une liste qui ne peut pas être lue est une erreur, jamais une liste vide ; les commandes que citent les messages de la plateforme sont vérifiées contre la CLI (v2.38.3), comme celles de cette bibliothèque (v2.38.4). Le frontend Node d'un build Go qui omet `build.node.version` ou `build.node.entrypoint` nomme la clé manquante au lieu d'une erreur interne (v2.38.4). |
| États cohérents (v2.38.1 à v2.38.4) | Un build refusé à l'admission ou avant son pipeline est clos (plus de « pending ») ; refusé avant son pipeline, il est `failed` dans `paas builds list` avec son refus, et ses tests sont `not_run` (v2.38.3), comme ceux d'un build en échec avant ses tests, au clone, à la préparation ou au build (v2.38.4) ; en pnpm et en Go, des copies `storage.seeds` sans `lifecycle.state_directory` sont refusées, au lieu d'être acceptées puis ignorées (v2.38.4) ; une release dont la fenêtre de stabilité est coupée par un redémarrage de la plateforme est jugée là où elle tourne, sans second déploiement ; la mise à l'échelle d'une app sans release en service nomme la dernière release, son état et sa raison. |
| Exécution ponctuelle (v2.38.0) | `paas run`, la mise à l'échelle et le redémarrage sont admis pendant la fenêtre de stabilité d'une release servie. |
| Index des codes de refus (v2.38.6, complété en v2.39.2 et v2.39.3) | Chaque code `ENV_…` que la plateforme peut rendre a sa ligne : clé ou fichier lu, règle, qui agit (`Cust` ou `Paas` et la capacité manquante, présumée quand le contrôle ne peut pas trancher) ; 1 413 lignes, exigées par un test généré qui lit aussi les scripts écrits dans les Tasks (v2.39.3). Chaque code `admission_…` a son texte. Quatre contrôles qui mêlaient un manque de la plateforme et une faute du dépôt ont chacun deux codes : `ENV_HEALTHCHECK_UNSUPPORTED`, `ENV_TECHNICAL_LIFECYCLE_BACKUP_UNSUPPORTED`, `ENV_TECHNICAL_HTTP_INSTALL_STEP`, `ENV_TECHNICAL_RUNTIME_OPTIONS_UNSUPPORTED`. La table complète est en annexe de [PAASXML-REFERENCE.md](PAASXML-REFERENCE.md). |
| Monorepo (v2.39.0, lu au push depuis v2.39.1) | `source.root` nomme le sous-répertoire de l'app : seul ce sous-arbre est lu, compté et exporté, ses chemins relatifs à lui, comme chaque chemin du paas.xml ; la configuration reste à la racine du dépôt et le commit est inchangé. Un répertoire réservé, sans fichier ou avec sa propre configuration est refusé en le nommant (`ENV_SOURCE_ROOT_INVALID`, `ENV_SOURCE_ROOT_MISSING`, `ENV_SOURCE_ROOT_CONFIGURATION`). Mesuré : une app Node poussée sous `apps/web/` sert son seul sous-arbre. Voie Dockerfile : non raccordée. |
| Node : membres, fichiers, pnpm (v2.39.0) | npm : `build.node.production_members` n'installe pour la production que les membres déclarés du workspace (`.` : le projet racine), mesuré avec npm 11.19.0. pnpm : `build.node.required_runtime_files` est vérifié après l'installation de production, et `build.node.package_manager_version` choisit un pnpm publié par la recette, le même que celui qu'épingle le `packageManager` du package.json s'il en épingle un (`ENV_PNPM_MANAGER_VERSION_CONFLICT`, `ENV_PNPM_MANAGER_VERSION_UNPUBLISHED`). |
| Préparation par défaut (v2.39.2) | Site statique, Python avec ses roues dans Git, Node préconstruit : `source.ignore`, `source.pinned` et `source.limits` y sont appliqués comme pour les autres recettes (un `.env` épinglé est copié comme donnée, jamais servi ; un fichier laissé de côté n'est ni compté ni exporté ; les budgets déclarés remplacent 10 000 entrées et 256 Mio). Le plan et le push jouent ses contrôles : un lien symbolique, un nom réservé ou un budget dépassé est refusé dès `paas config plan`, avec le code et le chemin. Mesuré : un site statique poussé avec un `.env` épinglé et une page laissée de côté se construit et sert, la page répond 404. |
| Sites statiques sur leur ligne (v2.39.3) | La recette `static-nginx-1.30.6-alpine3.24-v1`, catalogue `2026.10.15.static.1` (ligne `static`) : nginx 1.30.6, pcre2 corrigé ; la 1.30.4 de toutes les autres lignes est refusée par la porte CVE par défaut depuis le 2026-10-15. Mesuré : un site poussé sur cette ligne se construit sans exception de sécurité et sert ses pages. |
| pnpm comme données (v2.40.0 à v2.40.3) | La ligne Node 24 pnpm publie, comme données de son catalogue (`2026.10.15.node.8`), pnpm 10.34.6, 11.10.0, 11.20.0, 11.21.0, 11.24.0, 11.27.1, 11.28.2, 12.3.4, 12.4.2, 12.5.1, 12.6.0, 12.8.2, 12.9.1 et 12.11.2. L'épingle `packageManager` est servie par sa version, ou par la dernière version publiée de sa majeure (10.15.1, 10.27.0, 10.28.0 et 11.9.0 par 10.34.6 et 11.28.2 : leurs versions ont trois HIGH sur le verrou installé) ; sans épingle, par le pnpm que la ligne sert pour le format du verrou (9.0 : 10.34.6), qui doit satisfaire `engines.pnpm` ; `build.node.package_manager_version` l'emporte. La preuve du build note l'épingle et la version servie. pnpm 10 lit les overrides de package.json ; avec lui, un `.npmrc` qui fixe `use-node-version` est refusé. Un catalogue antérieur garde ses versions. Un override écrit `catalog:` ou `catalog:<nom>` vaut la version que le catalogue de l'espace de travail donne au paquet, comme pour pnpm (v2.40.2). `pnpm-workspace.yaml` admet, au plan comme à la préparation, les réglages sans effet sur ce qui est téléchargé, dont ceux du `.npmrc` inerte écrits comme pnpm 10 et suivants les écrivent (`publicHoistPattern`, `shamefullyHoist`, `nodeLinker`, `linkWorkspacePackages`…) ; tout autre réglage est refusé au plan, nommé (`ENV_PNPM_WORKSPACE_SETTING_UNSUPPORTED`, v2.40.3). |
| Frontend pnpm d'un build Go dans un sous-dossier (v2.40.0, v2.40.2) | `build.node.root` (`web`) : le projet pnpm y est lu (verrou, espace de travail, `.npmrc`), installé et construit avec le pnpm de son épingle ; les sorties (`build.node.outputs`, `web/dist`) restent relatives à la racine ; catalogue `2026.10.15.go.7` ou suivant. Le pnpm du frontend est l'un de ceux que porte l'image de préparation de la recette Go du catalogue nommé : un catalogue antérieur à sa publication est refusé au plan, et le message nomme le catalogue courant (`ENV_GO_FRONTEND_PNPM_UNAVAILABLE`, `2026.10.16.go.8`, v2.40.2). Un dossier sans verrou est refusé en nommant le verrou attendu. Le module d'entrée de ce frontend peut être `.tsx` ou `.jsx`. |
| Module Node lancé (v2.41.0) | En npm comme en pnpm, `argv` lance `node <module> [arguments]` (16 arguments au plus) où le module est : un fichier du dépôt (module `.js`, `.mjs`, `.cjs`, `.ts`, `.mts`, ou lanceur sans suffixe nommé par le `bin` de son package.json ou ouvert par un shebang node, `packages/cli/bin/n8n`) ; un module produit par le build sous une sortie déclarée (`build.node.outputs`, `dist/server/main.js`), que le build exige (`ENV_NODE_LAYOUT_REQUIRED_MISSING`) ; le binaire déclaré d'une dépendance de production (`node_modules/next/dist/bin/next`), confirmé par le verrou puis par le `bin` installé (`ENV_NODE_LAUNCHER_INVALID`). Prouvé : t0410 (les cinq formes, dont l'échec attendu), portkey sans greffe de `build/`. `pnpm-workspace.yaml` admet aussi les réglages relevés dans les arbres et mesurés sans effet sur l'installation figée (hoist, symlink, pmOnFail sauf download, toute valeur de verifyDepsBeforeRun…) ; autoInstallPeers et injectWorkspacePackages valent ceux du verrou. |
| Scripts de build amont (v2.42.0, v2.42.1) | Le script de build est lu comme son gestionnaire le lance : `npm run S --ws` ou `-w <projet>`, `pnpm -r` ou `--filter <projet>` (nom, nom sans portée, ou `./dossier`), `turbo run S --filter` (tous les projets si la tâche dépend de `^S`) lancent le script des projets sélectionnés, avec ses crochets `pre` et `post` ; l'exécutable d'une dépendance que le verrou épingle pour le projet ou pour la racine (`tsx`, `turbo`, `nest`, `ng`), `npx`, `pnpm exec`, et une substitution `$(…)` simple sont lus. Une commande non résolue nomme son script et son programme. En npm, `build.node.build_exec` se déclare seul (`npm exec`, hors réseau). Prouvé : sync-in, construit par `npm run build --ws` (Nest et Angular). |
| Site construit par npm ou pnpm (v2.43.0) | `build.static.publish_root` dans une recette npm ou pnpm : le build (`build.node.build_script` ou `build_exec`, installation hors réseau depuis le verrou) produit le dossier, que seul le serveur HTTP de la plateforme sert (nginx de la ligne statique, racine en lecture seule) ; aucun processus Node, aucune autre sortie, ni service, ni volume, ni secret. La fin du build vérifie l'index.html du dossier. Prouvé : digitranscode, litechat, bentopdf (npm, Vite), t0430 (pnpm). |
| Archive de release publiée (v2.43.0) | Runtime static : `build.static.archive` (url d'un fichier de release GitHub, sha256, root facultatif) remplace un dossier de l'arbre ; la préparation l'acquiert (une redirection, vers l'hôte des archives de GitHub), vérifie la SHA-256 et chaque entrée, puis publie le dossier. Prouvé : phanpy. |
| En-têtes de réponse d'un site (v2.43.0, v2.43.1) | `web.headers` (site publié seulement) : Cross-Origin-Opener-Policy, Cross-Origin-Embedder-Policy, Cross-Origin-Resource-Policy, Content-Security-Policy (et Report-Only), une fois chacun. X-Frame-Options, Referrer-Policy, Permissions-Policy, X-Content-Type-Options, HSTS et X-XSS-Protection sont imposés par la bordure à toutes les apps et refusés. Prouvé : COOP et COEP de digitranscode, en-têtes de bentopdf. |
| Archives npm hors registre (v2.43.1, v2.43.2) | `build.node.embedded_archives` : une archive .tgz du dépôt où qu'elle soit ; `build.node.remote_archives` : une archive https d'un autre hôte, par l'adresse exacte du verrou et sa SHA-256, acquise comme celles du registre (agent HTTP nommé). Gros paquets : `build.node.archive_profile` large-browser-assets-v1. Prouvé : bentopdf (xlsx de cdn.sheetjs.com, deux archives de vendor/). |
| Go 1.27.2 et variantes (v2.44.0) | Catalogue `2026.10.16.go.9` : chaque recette Go sur Go 1.27.2 (la stdlib de 1.27.1 porte trois HIGH) et l'outillage Wolfi v8 ; nouvelles variantes : git sans frontend (`runtime.packages` git), git avec un frontend npm, cgo (`build.go.cgo`) sans frontend, avec un frontend npm ou pnpm, servies par un runtime glibc 2.44 Wolfi. Une combinaison sans variante est refusée en nommant les variantes proches. `build.go.binaries[].tags` passe ses étiquettes à `go build -tags`. Prouvé : gogs (git), navidrome (cgo + npm, étiquettes), vikunja (cgo + pnpm). |
| vendor/ livré et replace en bloc (v2.44.0) | `build.go.vendor` : `verify` compare le vendor/ livré, fichier par fichier, à celui que l'acquisition vérifiée reconstitue depuis go.mod et go.sum, et nomme le premier module qui diffère ; `rebuild` le reconstitue. Le vendor/ livré n'entre jamais dans le build (ni son .env, ni son .gitmodules). `replace ( … )` en bloc admis, un répertoire refusé ; go.work reste refusé. Prouvé : plik (verify : 3 794 fichiers identiques ; v2.44.1 : le push ne lit plus rien sous le vendor/ déclaré). |
| Étapes de l'étage Go (v2.44.0) | `build.steps` d'un build Go (hors frontend Yarn) : un générateur à la version que go.mod requiert (`go run <module>/<paquet>@<version>`, ses modules acquis par la préparation et servis hors réseau), un paquet du module (`go run ./…`), un outil de go.mod (`go tool`), `cp` et `mkdir` ; dans l'ordre, avant `go build`, et rejouées avant les tests. go generate et tout shell sont refusés en nommant l'étape. Prouvé : readeck (templ generate, documentation), fathom (packr2 embarque le tableau de bord). |
| Verrou npm ancien (v2.44.0) | Les archives du registre officiel qu'un npm ancien enregistre en http sont acquises en https, vérifiées par l'intégrité du verrou ; un nom publié avant les minuscules obligatoires (JSONStream) est admis. |
| Extensions PHP (v2.45.0) | Catalogue `2026.10.16.php.24` : sqlite3, tidy et imap, chacune servie par sa recette (full-v10 et l'extension : `full-sqlite3-v12`, `full-tidy-v13`, `full-imap-v14`), choisie par `build.recipe` et ses 33 extensions dans l'ordre du catalogue. Le plan nomme une extension inconnue (`ENV_PHP_EXTENSION_UNKNOWN`), une extension qu'aucune recette ne porte (`ENV_PHP_EXTENSION_UNAVAILABLE`), la recette qui porte la liste déclarée (`ENV_PHP_RECIPE_EXTENSIONS_MISMATCH`), et, en `composer-install-lock-v1`, l'extension que le verrou exige et que l'image ne charge pas (`ENV_PHP_EXTENSION_UNDECLARED`). Prouvé : Wallos (sqlite3), Agorakit (imap, nommée au plan avec sa recette sur full-v10). |
| Sources Composer (v2.45.0) | Archives des instances GitLab publiques gitlab.com et framagit.org (l'archive de l'API au commit du verrou), comme api.github.com et codeberg.org. Dans un inventaire livré (`composer-layout-git-v4`), un paquet sans commit (branche, ou sans source) dont l'arbre livre les fichiers est admis, identifié par leur empreinte au reçu de préparation ; les refus nomment le fichier lu, le paquet et sa source. Prouvé : Agorakit (balping/json-raw-encoder depuis gitlab.com, au reçu de l'image) ; OJS planifié en inventaire livré sur l'archive exacte (citation-style-language/locales, branche master, 72 fichiers) ; v2.45.1 : une archive qui contient un lien interne au paquet est acquise (suin/php-rss-writer). |
| Greffons Composer (v2.45.0) | Ce qu'un greffon autorisé (`composer_plugins`) installe hors de `vendor/` (le thème d'Omeka S dans `themes/default`, les modules de `composer/installers`) entre dans l'image, avec son reçu `/opt/paas-dependencies/composer.install-paths.json`. `build.outputs` reste non raccordé en PHP. Prouvé : Omeka S sans greffe (thème au reçu, 25 fichiers ; /themes/default/asset/css/style.css servi). |
| Node servi par Yarn classique (v2.46.0 à v2.46.2) | Recette `node-24.20.0-yarn-classic-v1` (catalogue `2026.10.07.node-yarn.1`) : le projet racine, verrouillé par son yarn.lock (Yarn 1.22.22), est installé hors réseau depuis le miroir du verrou, sans script de dépendance ; construit par `build.node.build_script` ou `build_exec` ; ses `outputs` sont gardées après l'installation de production, `required_runtime_files` vérifiés, `runtime_exclude_paths` laissés hors de l'image ; lancé par `node <module>` (fichier de l'arbre, sortie du build, ou binaire déclaré d'une dépendance de production verrouillée). Services, cycle de vie (fichiers de démarrage, installation HTTP, comptes) et `lifecycle.init` comme en npm (paas-entry). La version de Yarn déclarée est lue avec le paas.xml : une autre Yarn classique est refusée (`ENV_TECHNICAL_YARN_VERSION`), Yarn berry (2 et suivants) est nommé comme recette non publiée. Prouvé : t0461 (PostgreSQL en TLS, installation HTTP, compte initial et compte supplémentaire), stable sans redémarrage. |
| Étapes d'un frontend Yarn (v2.46.0) | `build.steps` d'un frontend Yarn de build Go : une étape lance l'exécutable d'une dépendance que le package.json déclare et que le yarn.lock épingle (`node_modules/.bin`, hors réseau). Prouvé dans le pipeline : gotosocial 0.22.1 (`ts-patch install`) ; son build Go s'arrête ensuite, ses dépendances (go-xunsafe) exigeant Go < 1.27 (section 6). |
| vendor/ Go et .gitignore (v2.46.1) | `build.go.vendor` `verify` n'exige plus du vendor/ livré un fichier que `go mod vendor` écrit et que le .gitignore de l'arbre écarte de Git ; le reçu de préparation le nomme (gotosocial : trois `.envrc`). |
| Comptes et variables (v2.46.2) | Une étape qui lit `account.*` sans compte initial déclaré (`account`) est refusée au plan, qui nomme l'étape ; les étapes d'un compte supplémentaire lisent `user.*`. |

## 5 quinquies. Disponible de v2.47.0 à v2.48.1 (en production du 2026-10-17 au 2026-10-18)

| Sujet | Ce qui change |
|---|---|
| Images publiées tenues à jour (v2.47.0) | Chaque image que la plateforme publie (recettes, outillage, bases admises des Dockerfile) est rescannée chaque jour, et la révision corrigée qu'elle doit est suivie (`paas builds bases`). Un build refusé pour des failles de son image de base nomme la révision corrigée publiée. `paas apps security-updates <app> --mode manual|automatic` : en manuel (défaut), une alerte ; en automatique, la plateforme pousse un commit qui ne change que le `paas.xml`, le construit et le sert. |
| Routes refusées en PHP (v2.47.0) | `web.deny_routes` (32 au plus) : un chemin quelle que soit sa casse, son extension ou un `-` ou `_` en tête, et un paramètre de la chaîne de requête par nom et valeur, refusés (403) avant les règles de l'app. |
| npm, Yarn, pnpm (v2.47.0) | npm : `build.node.peer_dependencies` (`legacy`) ou le `.npmrc` ; le plan rend le verdict de `npm ci` sur les pairs du verrou. Étapes de build : le programme est l'exécutable que publie l'archive verrouillée. Yarn : npm dans l'image de compilation (catalogue `2026.10.17.node-yarn.2`). pnpm 10 garde le Node de la recette. |
| Valeurs que vous fournissez (v2.48.0) | `secrets.<NOM>.provide` (`tenant`) : la release, construite, testée, scannée et signée, les attend toutes (`awaiting_secrets`, erreur `secrets_not_provided`) ; `paas secrets provide NOM` (entrée standard ou fichier, jamais en argument) en fournit une, et la release repart sans nouveau push ; `paas secrets provided` dit leur état. |
| Releases et suivi (v2.48.0) | Release appliquée à 0 réplique (`paas scale web 0`) : publiée dormante (`scaled-zero`) ; `paas scale web 1` la sert. Fenêtre de stabilité à trois horloges (placement et tirage, démarrage, observation). `paas ps` : pods de la release courante ; `paas logs --since` ; `paas logs --process <nom>` : les lignes d'un processus par le nom que lui donne paas.xml, les exécutions d'un cron comprises (v2.73.12) ; journal de la release et audit de l'app. |
| Installation (v2.48.0) | Comptes initiaux créés après les contrôles HTTP, chaque étape réussie consignée ; une installation inachevée reprend, recommence ou s'arrête selon `lifecycle.interrupted`. Sortie des commandes install, prepare et init en échec publiée (secrets masqués). |
| Qui doit agir (v2.48.0, v2.48.1) | L'imputation est figée avec le verdict, avec ses règles et sa date ; la lecture des règles du jour s'affiche à côté (`now`). v2.48.1 : un refus causé par un manque publié de la plateforme (paquets de production d'un `vendor/` livré, frontal Node d'une app PHP) lui est imputé ; un contrôle déclaré (`lifecycle.checks`, `lifecycle.file_checks`) en échec publie la valeur obtenue et l'attendue, piste côté locataire. |
| Plans plus exacts (v2.48.0, v2.48.1) | Erreur de syntaxe XML nommée (ligne, colonne, balise), clé fautive gardée à la projection, fichier absent nommé. v2.48.1 : la recette à déclarer telle que le catalogue la publie (verrou d'un autre gestionnaire), chaque écart d'une variante Go nommé, chaque chemin de `build.frontend.paths` nommé avec ce qui le casse ; un plan PHP accepté en 2.47.1 que la croissance de l'entrée de 2.48.0 refusait se planifie de nouveau. |

## 5 sexies. Disponible de v2.49.0 à v2.49.7 (en production du 2026-10-18 au 2026-10-19)

| Sujet | Ce qui change |
|---|---|
| Base PostgreSQL héritée (v2.49.0) | Une app vivante qui a une base PostgreSQL créée par l’API des addons (`paas addons`) et qui déclare PostgreSQL dans son `paas.xml` la garde : la plateforme la reprend telle quelle (même cluster, mêmes données ; image, instances, stockage et rôles inchangés) au lieu de refuser le plan ; `DATABASE_URL` vient alors de la base réservée, sous TLS vérifié. Une base à plusieurs instances (plans business, enterprise) est refusée par son nom (`N2_LEGACY_POSTGRES_ADOPTION_SHAPE_UNSUPPORTED`) ; MySQL, Redis et MongoDB hérités restent refusés. |
| Mises à jour de sécurité : la méthode (v2.49.0) | En mode automatique, vous choisissez comment la révision corrigée arrive : `commit` (par défaut) l’intègre à la branche de l’app ; `branch` la sert depuis la branche de la plateforme et laisse la vôtre intacte (votre prochain push reconstruit avec la révision qu’il épingle). `paas apps security-updates <app> --method commit\|branch`, la page Sécurité de la console, ou `PUT /v1/apps/{app}/security-updates` (`{mode, method}`) ; `GET` rend les options offertes à l’app, chacune décrite. Une app construite depuis son Dockerfile garde l’alerte seule ; une app dont la plateforme pilote la configuration (N3) n’est servie que depuis sa branche de livraison. |
| Suppression d’une app (v2.49.0) | Une app supprimée reste restaurable pendant le délai de la corbeille (5 minutes aujourd’hui), puis tout ce qu’elle laisse est effacé, étape par étape, chacune revérifiée : processus, routage, services (réservés et hérités), volumes, images, dépôt Git, enregistrements. Ce qu’une app vivante utilise (dépôt, nom DNS) n’est jamais effacé. |
| Corrections (v2.49.0) | Une release réhabilitée (prête et stable après un premier verdict `crashloop`) ne montre plus son échec : une app servie n’a pas de dernière erreur. |

## 5 septies. Disponible depuis v2.50.0 et v2.50.1 (en production depuis le 2026-10-19)

| Sujet | Ce qui change |
|---|---|
| Yarn berry (v2.50.0) | Recette `node-24.20.0-yarn-berry-v1` (catalogue `2026.10.19.node-yarn.3`) : une app Node servie par Yarn 3 ou 4, et le frontend Yarn berry d’un build Go (lignes Go 1.26 et 1.27), installés hors ligne par le Yarn publié (3.2.1, 3.6.3, 3.8.7, 4.11.0, 4.13.0, 4.17.1, 4.18.1) depuis un miroir que la préparation remplit et vérifie. `enableScripts: false` et `nodeLinker: node-modules` imposés ; un `yarnPath` commité est admis s’il est la release publiée (son empreinte) ; correctifs `patch:` appliqués hors réseau. Yarn exécute les scripts `preinstall`, `install` et `postinstall` du projet : le plan les lit comme des commandes du build. |
| Distribution Node installée (v2.50.0) | `build.node.dependency_mode` = `installed-git-v1` (avec `build.node.root` pour un projet sous la racine, `backend`) : un arbre qui livre son `node_modules` de production (paquet npm avec ses dépendances embarquées, sortie de `pnpm deploy`) est servi tel quel par la recette npm, sans téléchargement, installation ni build. Le plan vérifie l’arbre contre l’inventaire que le gestionnaire a laissé (pnpm : `.modules.yaml` et `.pnpm/lock.yaml` ; npm : `.package-lock.json` ; sinon les `package.json` installés), le build chaque manifeste installé (résolution de Node ; plages du semver de npm, `overrides` et `resolutions` appliqués, sans inventaire). Gestionnaire, verrou, archives et build sont refusés avec ce mode (`ENV_NODE_INSTALLED_OPTIONS`). |
| Build Node (v2.50.0) | `build.resources.node_heap_mb` (256 à 8192 Mo) fixe le tas du build en npm, pnpm et Yarn ; `build.env` et `build.steps` (commandes du build, chacune dans son dossier) en npm, pnpm, Yarn et frontends Go ; `build.node.projects` : autres projets npm que le build installe ; site produit par un build Yarn (`build.static.publish_root`) ; `build.node.runtime_dependencies` : devDependencies que le module servi charge au lancement, installées avec la production (npm). |
| Verrous et archives (v2.50.0) | `package-lock.json` version 1 (sha1) lu comme npm 7 et plus le lit ; archives Git npm d’une instance GitLab publique (`forge` = `gitlab`) ou de Codeberg ; dépendances `file:` de l’arbre et `devEngines.runtime` en pnpm ; réglages neutres de `pnpm-workspace.yaml` ; 128 fichiers lus par l’admission. Go 1.26.9 (catalogue `2026.10.19.go126.2`) pour les modules qui refusent Go 1.27. |
| Corrections (v2.50.0) | Moteur IMAP privé : image reconstruite et réépinglée (l’ancienne avait disparu du registre). Image d’exécution Node minimale : librt, libutil et libanl (modules natifs). pnpm : `engines.pnpm` choisit le pnpm publié ; verrou lu jusqu’à 16 Mio ; paquet d’archive Git ou distante refusé au plan, nommé. `ENV_AUTO_INPUT_INCOMPLETE` nomme le fichier en cause. |
| Corrections (v2.50.1) | Une réponse passagère d’un registre, d’une forge ou du proxy des modules Go (429, 500, 502, 503, 504) ou une coupure, à l’ouverture ou en cours de téléchargement, est retentée depuis zéro après 2 puis 4 s, trois essais au plus dans le temps de l’acquisition : paquets npm, Yarn classique et berry, archives Git, archive d’un site, PyPI, modules Go, pnpm. Toute autre réponse est refusée au premier essai ; le refus nomme la cause et les essais. Une indisponibilité qui dure n’est plus imputée à votre déclaration (`ENV_STATIC_ARCHIVE_UNAVAILABLE`, `ENV_GO_GENERATOR_ACQUISITION_UNAVAILABLE`). |

## 5 octies. Disponible depuis v2.51.0 à v2.51.3 (en production depuis le 2026-10-20)

| Sujet | Ce qui change |
|---|---|
| Paquets ajoutés, extras et groupes (v2.74.57) | `build.python.additional_packages` : des paquets du registre officiel, chacun à sa version exacte (`gunicorn==23.0.0`), 16 au plus, ajoutés à la liste que la plateforme produit : un serveur que le projet laisse à son déploiement ; à côté d'une liste exacte de l'arbre, ils sont refusés (`ENV_PYTHON_ADDITIONAL_PACKAGE_UNUSED`). `build.python.extras` et `build.python.dependency_groups` : ce que le projet déclare à côté de ses dépendances de production, lu dans `uv.lock`, `poetry.lock` ou la liste produite. Une liste produite avec d'autres valeurs est périmée (`ENV_DEPENDENCY_LIST_STALE`). |
| Recette Python simple (v2.51.0) | La recette Python simple lit le `paas.xml` : `build.python`, `build.env`, `build.steps`, cycle de vie (`lifecycle.*`), comptes, processus internes ; PostgreSQL 16 en TLS vérifié (par le pilote de l’app : psycopg 3 ou psycopg2) et Redis 7.4. Listes figées lues depuis `poetry.lock`, `uv.lock`, `Pipfile.lock` ou un `requirements.txt` épinglé avec ses empreintes. Un paquet sans roue pour l’interpréteur se déclare dans `build.python.source_builds` : il est construit depuis le sdist épinglé, hors réseau, et les bibliothèques que la réparation intègre à la roue sont analysées par le scan. Montages persistants ; Dockerfile amont déclarable (`build.source_dockerfile`). |
| Listes de dépendances produites par la plateforme (v2.51.0, EX-23) | Un arbre sans liste exacte (npm sans `package-lock.json`, Python à plages ou sans empreintes dans `requirements.txt`, `pyproject.toml` ou `setup.cfg`, Composer sans `composer.lock`) n’a rien à ajouter : au push, la plateforme résout la liste une fois, depuis le registre officiel, avec les empreintes, et l’écrit dans le Git de l’app (`paas/dependencies/`, provenance `paas/dependencies.json`) sur la branche `paas/dependency-list/<id>`. Mode `automatic` (par défaut) : intégrée à votre branche par avance rapide ; `manual` : proposée, acceptée par `paas dependencies accept`. La liste est figée : chaque build l’installe hors réseau, le reçu dit qu’elle vient de la plateforme ; elle ne change que sur demande (`paas dependencies produce`). Liste modifiée, périmée ou d’une autre app : refusée par son nom. CLI `paas dependencies list\|show\|produce\|accept\|mode`, page Sécurité de la console, API `/v1/apps/{app}/dependency-lists`. |
| Verrou Yarn réparé (v2.51.0, R-0090.3) | Frontend Yarn 1 d’un build Go dont le `yarn.lock` a des entrées hors de leur plage : la plateforme les répare une fois de la même façon (registre, empreintes, plan, reçu). Votre `yarn.lock` n’est pas modifié ; les builds suivants installent la liste réparée hors réseau. |
| Manifeste npm hors racine (v2.51.0) | `build.node.manifest` nomme le `package.json` qu’un arbre garde sous la racine (`install/package.json`), pour un projet npm à la racine sans `package.json` : la préparation le place à la racine de la copie de build, le reçu le nomme. |
| Corrections (v2.51.0) | Composer : un métapaquet est admis dans un verrou, sans archive à acquérir. |
| Corrections (v2.51.1) | Listes npm et Yarn produites : les résolveurs s’exécutent en service (ils sortaient sans résultat). Constructions Python depuis la source : l’inventaire des bibliothèques intégrées est exporté là où la build écrit (la build échouait). `paas builds rebuild` d’un commit dont la liste est à produire la fait produire, comme un push ; un refus restant nomme `paas dependencies produce`. CLI : un build en échec à sa préparation se lit « failed ». |
| Corrections (v2.51.2) | Porte CVE : le refus du scan et les mises à jour de sécurité ne proposent une révision corrigée de la recette que si le dernier rescan quotidien de son image ne relève aucune faille CRITICAL ou HIGH et qu’elle est publiée après le catalogue du plan : une révision devenue vulnérable n’est plus proposée. `paas dependencies accept --app` accepte le nom de l’app. Mode `manual` : un push ou une reconstruction d’un commit dont la liste est proposée rejoint cette proposition, sans seconde production. Constructions Python depuis la source : l’inventaire des bibliothèques intégrées nomme le paquet source de chacune, que le scan rapproche des avis de sécurité. |
| Corrections (v2.51.3) | Liste des apps supprimées (`GET /v1/apps?lifecycle=deleted`, `paas apps deleted`) : servie par pages de 100 au plus (`limit`, `offset`, `meta.total`), les plus récemment supprimées d’abord, sans builds, installation ni panne ; la liste des apps ne lit plus ni SBOM ni journal de tests. Recette Python 3.12 Wolfi : la préparation tourne sur l’image de build de la recette ; sa révision de sécurité Python 3.12.15 sera utilisable une fois son catalogue publié. |

## 5 nonies. Disponible depuis v2.52.0 (en production depuis le 2026-10-22 ; corrections v2.52.1 et v2.52.2 le 2026-10-23)

| Sujet | Ce qui change |
|---|---|
| Services des apps Node et Go (v2.52.0, R-0019.1 à R-0019.3) | Redis 7.4 et MariaDB 11.8 à côté de PostgreSQL 16, MySQL 8.4 et MongoDB : trois services privés au plus, un de chaque réservation, et la capture du courrier. Redis : `persistence` `aof`, `eviction` `noeviction`, liaison `REDIS_URL` et `REDIS_SSL_CA` ; son `local_endpoint` ouvre un tunnel local en TLS vérifié. MariaDB : réservée comme MySQL avec son moteur, liée par `MYSQL_URL`. Image `paas-entry` de cette version. |
| Services des apps PHP (v2.52.0, EX-06, R-0019.3) | MariaDB 11.8, PostgreSQL 16 et Redis 7.4 en plus de MySQL 8.4 : trois services au plus, un de chaque réservation. L'entrée PHP lie et vérifie chacun avant de servir (PostgreSQL en `verify-full`, Redis en TLS avec AUTH). Avec un cycle de vie, PostgreSQL demande une recette à `pdo_pgsql`. Une app qui ajoute un service garde son installation. |
| Extensions PostgreSQL (v2.52.0, R-0019.6) | Toute liste des dix extensions de l'image publiée, chacune à sa version, sur tous les runtimes qui servent PostgreSQL. PostGIS et PostgreSQL 17 : pas encore. |
| Bases MySQL et MariaDB (v2.52.0, R-0029.3) | `databases` : sept bases nommées au plus, liées par `MYSQL_DATABASES_JSON` ; `privileges` `CREATE_DATABASE` : l'app crée ses bases `app_*`, aucune autre. PHP, Python simple, Node, Go. Fixés à la création du service. |
| Réglage serveur (v2.52.0, EX-07) | `options` `log_bin_trust_function_creators` à `true`, liste close ; le serveur réservé tourne sans journal binaire. |
| Corrections (v2.52.0) | Avec PostgreSQL et MySQL ou MariaDB, `DATABASE_URL` nomme toujours PostgreSQL : son ordre dépendait d'identifiants aléatoires (recette Python simple). |
| Corrections (v2.52.1) | Les préparations du build (PHP, Go, npm, pnpm, Node installé) admettent les profils de service composés comme le plan de contrôle : Redis en Go et en Node, MariaDB en PHP et en pnpm, bases nommées et droit `CREATE_DATABASE`, extensions PostgreSQL. Elles les refusaient en v2.52.0 (`ENV_AUTO_N2_PROFILE_IDENTITY`, `ENV_GO_N2_IDENTITY`, `ENV_NPM_N2_IDENTITY`, `ENV_PNPM_N2_IDENTITY`). |
| Corrections (v2.52.2) | Un service ajouté à une app déjà installée (un Redis à côté de sa base) garde l'instance en Node, Go, Python et Ruby, comme en PHP : l'entrée arrêtait chaque démarrage (`ENTRY_LIFECYCLE_IDENTITY_CHANGED`, `TECHNICAL_IDENTITY_CHANGED`). Un service retiré ou déplacé reste refusé. Image `paas-entry` de cette version. |

## 5 decies. Disponible depuis v2.56.0 (en production depuis le 2026-10-25)

| Sujet | Ce qui change |
|---|---|
| Borne haute de PHP (v2.74.57) | `build.php.composer_ignore_php_upper_bound` : un verrou dont les paquets s'arrêtent à un PHP plus ancien (`php <8.2`) s'installe sur le PHP de la recette (`--ignore-platform-req=php+`) ; la borne basse reste contrôlée. |
| Composer (R-0006, PR-0072, EX-12.2) | Inventaire `installed.json` au format de Composer 1 lu et analysé ; un `vendor/` livré avec ses paquets de développement entre dans l'image avec ses seuls paquets de production ; `build.php.composer_project` (projet Composer hors racine) ; archives sans commit épinglées par le `paas.xml` (`build.php.composer_archives`, `build.php.composer_archive_hosts`) ; `npm-asset` et `bower-asset` acquis du registre npm par leur intégrité ; `build.php.composer_moved` (un commit verrouillé lu dans le dépôt GitHub qui le sert encore) ; greffon `cweagans/composer-patches` déclaré, ses correctifs des fichiers de l'arbre. |
| Apps PHP (PR-0074, EX-16, R-0004.6) | `storage.writable` ; `web.extensionless` (`php`, `html` : une adresse sans extension servie par son fichier) ; `source.limits.private_paths`, la borne des chemins privés jusqu'à 128. |
| Frontaux npm de PHP et Ruby (PR-0033) | `build.frontend.mode = build-node-v1` : la plateforme construit le frontal npm, ses sorties seules entrent dans l'image ; en PHP, après Composer (`build.frontend.after_composer`), copié vers une cible déclarée (`build.frontend.target`, collisions nommées), `build.files` (fichiers qu'un amont fait créer avant son build) ; un projet npm sans verrou a le sien produit une fois ; projets npm à côté d'un projet sous la racine ; workspaces déclarés par motifs. |
| Gems Ruby (PR-0032) | Les gems du `Gemfile.lock` acquises depuis rubygems.org, vérifiées et installées hors réseau, sources GIT comprises ; un `Gemfile` sans verrou a son `Gemfile.lock` produit une fois par la plateforme ; `build.files` ; `build.ruby.bundle_with` (groupes facultatifs installés et chargés). |
| Installation et comptes (PR-0023) | Une étape HTTP déclare la cible du formulaire qu'elle lit (`action`) et lit des valeurs de sa réponse par une expression (`capture_regex` : un jeton anti-CSRF d'une page HTML), reprises dans le chemin d'une étape suivante, masquées où l'étape le dit ; l'entrée Ruby crée un compte par les formulaires de l'app, comme l'entrée PHP ; un compte se connecte avec un secret déclaré. |
| Mot de passe de bordure (EX-17) | `edge.access.basic_auth_secret`, toutes les recettes sauf le Dockerfile : voir [PAASXML-SECURITE.md](PAASXML-SECURITE.md). |
| Processus (PR-0026, EX-03) | Voir la section 4 : workers, crons et release dans leurs propres pods en Node, PHP et Go ; app sans web ; workers et crons du conteneur dans toutes les recettes ; la fenêtre de stabilité d'une release surveille chacun de ses processus. |
| Stockage (EX-18, EX-11.3) | `storage.links` en Node et Go ; `source.ignore_directories` : un dossier de l'arbre laissé de côté entier (ni lu, ni compté, ni exporté, ni dans l'image). |
| Sources (EX-14, R-0076.1) | `source.gitlinks` : chaque sous-module (chemin, URL https publique, commit ; 11 au plus) acquis à son commit par la préparation et inscrit au reçu (`gitlinks.json`) ; un sous-module privé se laisse de côté par `source.ignore_directories`. Arbres jusqu'à 100 000 fichiers et 200 000 entrées avec les dossiers, lus par le protocole Git ; au-delà, refus avec les deux comptes et les deux bornes. |
| Sites statiques (EX-15, EX-19) | `build.static.index` ; la racine du dépôt publiable ; les entrées cachées et les fichiers de la plateforme laissés de côté de tout dossier publié, inscrits au reçu. |
| Dockerfile (R-0025.1) | `build.dockerfile` : `path`, `context`, `target` ; bases tierces admises par la liste publiée, jamais une image d'application ; le Dockerfile lu comme BuildKit le lit. |
| Profils N3 et composition (R-0025.4, R-0025.2) | Un `paas.xml` qui nomme la recette d'un profil N3 (`seafile13-native-closure-v1`, `node24-pnpm11-python312-closure-v1`) est projeté sur le profil et jugé comme son `paas.toml` publié. `processes[].build` (l'image propre d'un processus) se déclare et se refuse à sa clé tant que la plateforme construit une image par push. |
| Corrections (v2.56.0) | Les plans PHP et Ruby techniques portent le code de leur préparation par son empreinte : une app replanifie à son prochain push. Un plan retenu par la détection nomme ses codes. Un champ de formulaire d'installation fait des seules liaisons publiques d'un service n'est pas un secret ; un secret composé avec du texte sous un nom sensible est admis, rendu entier comme secret. Une archive d'un hôte déclaré suit ses redirections https. |

## 5 undecies. Disponible depuis v2.57.0 (en production depuis le 2026-10-25)

| Sujet | Ce qui change |
|---|---|
| Go sans processus web (EX-03.1, PR-0026) | Chaque recette Go des catalogues `2026.10.25.go.11` et `2026.10.25.go126.3` publie les profils `web`, `worker` et `job` : une app Go dont le seul processus est un worker (sans port ni route, sondé par sa commande `healthcheck.type` `exec` ou par un port local `tcp`) est servie ; jusque-là refusée (`ENV_PROFILE_UNKNOWN`). Une app dont les seuls processus sont des crons est servie depuis v2.57.1 (section 5 duodecies). |
| Go 1.27.3 et 1.26.10 | Recettes `go-1.27.3-*` et `go-1.26.10-*` dans ces mêmes catalogues, mêmes variantes que les lignes 1.27 et 1.26 ; outillages de build v10, images d'exécution glibc et git révisées. Un `paas.xml` qui nomme un catalogue Go antérieur garde sa recette, mais son image ne passe plus la politique CVE par défaut : passer à `2026.10.25.go.11` ou `2026.10.25.go126.3`. |
| Ruby 3.4.11 | Les deux recettes Ruby en Ruby 3.4.11 : `2026.10.25.ruby.7` (`ruby34-bundler-offline-v2`), `2026.10.25.ruby.9` (`ruby34-pnpm-offline-v1`, pnpm 10.34.6) et `2026.10.25.ruby.8` (pnpm 10.34.5) ; une image d'exécution commune ; fermetures de dépendances inchangées. Avec ces catalogues, `build.runtime_version` vaut `3.4.11`. Un `paas.xml` qui nomme un catalogue Ruby antérieur garde sa recette, mais son image ne passe plus la politique CVE par défaut : passer à ces catalogues. Les catalogues `2026.10.25.ruby.4`, `2026.10.25.ruby.5` et `2026.10.25.ruby.6` ne construisent pas (`RUBY_RUNTIME_ABI_UNSUPPORTED`) : ne pas les nommer. |
| Suppression d'une app | La purge qui suit la corbeille retire chaque objet avec ce qui le contrôle ; un objet sans contrôleur est retiré lui-même ; la fiche de l'app attend que ses objets soient partis. |

## 5 duodecies. Disponible depuis v2.57.1 (en production depuis le 2026-10-25)

| Sujet | Ce qui change |
|---|---|
| Apps faites seulement de crons (EX-03) | Une app sans processus web dont les seuls processus sont des crons (Node en npm et pnpm depuis v2.73.11 ; Go avec les catalogues `2026.10.25.go.11` et `2026.10.25.go126.3`) est servie : sa release est prête quand ses CronJobs la portent sur son image, `paas releases list` la lit `scheduled`, et les commandes qui gardent l'image en service (`paas run`, …) passent. Jusqu'en v2.57.0, sa release échouait (`admission_runtime_missing_or_ambiguous`) alors que ses crons tournaient. v2.73.14 : l'app passe à l'état `scheduled` à la promotion de sa release (elle restait en attente du premier déploiement), les exécutions de ses crons ne font plus son état, et une exécution en échec est l'événement `cron.run_failed` de l'app ; `paas status` dit qu'elle n'a pas de métriques et nomme sa dernière exécution en échec. |
| Crons à côté du web | Une exécution de cron en cours ne fait plus refuser la mise en service d'une app qui a aussi un web (`admission_runtime_unattributed_pod`) : elle est rattachée à son cron. |
| Suppression d'une app | La purge retire aussi le cluster MySQL de l'app (InnoDBCluster), et ce que des apps déjà purgées ont laissé. |

## 5 terdecies. Disponible depuis v2.58.1 (en production depuis le 2026-10-25)

| Sujet | Ce qui change |
|---|---|
| Meilisearch (EX-05) | Une app Go ou Node (npm, pnpm) déclare `services.<nom>.type` `meilisearch`, version `1.46.0` : la plateforme lui réserve un serveur dédié sur son image, en TLS vérifié (l'autorité et le nom du service), sa clé maîtresse dans son environnement, 1 Gi gardé, accessible aux seuls pods de l'app. L'app reçoit `MEILI_URL`, `MEILI_MASTER_KEY` et `MEILI_SSL_CA` ; `local_endpoint` ouvre un relais HTTP sur 127.0.0.1 qui parle TLS vérifié au serveur. Un Meilisearch qui démarre retient la release dans la fenêtre des bases (`N2_MEILISEARCH_PENDING_RETRY_SAME_BUILD`), et l'erreur `database_not_ready` le nomme. |

## 5 quaterdecies. Disponible depuis v2.59.0 (en production depuis le 2026-10-26)

| Sujet | Ce qui change |
|---|---|
| PostGIS (R-0019.6) | Une app Python, Ruby, PHP, Node ou Go déclare `postgis` (seul, avec `postgis_topology` ou avec d'autres extensions publiées) dans `services.<nom>.extensions` d'un PostgreSQL `16` : la plateforme lui réserve son PostgreSQL sur son image PostGIS (PostGIS 3.6.4, pgvector 0.8.7), en TLS vérifié, les extensions créées à l'amorçage, 512 Mi. |
| Images des services | Les images des services réservés des apps (PostgreSQL, MySQL, MariaDB, Redis, MongoDB, Meilisearch) sont rescannées chaque jour avec les images publiées ; elles ne sont pas des bases de Dockerfile. |

## 5 quindecies. Disponible depuis v2.60.0 (en production depuis le 2026-10-26 ; LDAP depuis v2.60.1)

| Sujet | Ce qui change |
|---|---|
| OpenSearch, RabbitMQ, S3, LDAP (R-0019.4, EX-05) | Une app Go ou Node (npm, pnpm, Yarn) déclare `services.<nom>.type` `opensearch`, `rabbitmq`, `s3` ou `ldap` à sa version publiée : la plateforme lui réserve son serveur dédié sur son image, en TLS vérifié (l'autorité et le nom du service), un utilisateur et l'identifiant du service dans son environnement, 1 Gi gardé, accessible aux seuls pods de l'app. L'app reçoit l'URL, l'utilisateur, le mot de passe ou la clé, l'autorité et les valeurs fixes du service (section 2) ; `local_endpoint` ouvre un relais sur 127.0.0.1 qui parle TLS vérifié au serveur. Un service qui démarre retient la release dans la fenêtre des bases (`N2_<TYPE>_PENDING_RETRY_SAME_BUILD`), et l'erreur `database_not_ready` le nomme. |

## 5 sexdecies. Disponible depuis v2.61.0 (en production depuis le 2026-10-26 ; plus de trois services à la fois depuis v2.61.2)

| Sujet | Ce qui change |
|---|---|
| Services en PHP (R-0019.4, EX-05, R-0019.3) | Une app PHP déclare un service de chaque réservation : PostgreSQL ; MySQL ou MariaDB ; Redis ; Meilisearch ; OpenSearch ; RabbitMQ ; S3 ; LDAP (huit au plus, trois jusqu'à v2.60.1). L'entrée PHP lie chacun (URL, utilisateur, mot de passe ou clé, autorité) et le vérifie avant de servir ; `local_endpoint` lui ouvre un relais sur 127.0.0.1 qui parle TLS vérifié au serveur. En Node et Go, neuf au plus (MongoDB en plus). |
| Volume déclaré | `services.<nom>.storage` d'un service, base comprise (v2.74.52) : `1Gi`, `2Gi`, `5Gi`, `10Gi` ou `20Gi`, réservé à cette taille, dans tous les runtimes qui le servent. |
| Annuaire LDAP | Le serveur réservé tient les liaisons simultanées dans sa mémoire réservée (256 Mi). |
| PHP 8.4.27 (catalogue `2026.10.26.php.26`) | Les quatorze recettes PHP en 8.4.27 (`php-8.4.27-apache-alpine-…`, mêmes extensions que la recette 8.4.26 du même nom) : la 8.4.26 porte CVE-2026-109618 (CRITICAL) et CVE-2026-109619 (HIGH), que la porte CVE par défaut refuse. Un `paas.xml` passe `build.runtime_version` à `8.4.27`, `build.recipe` à la recette 8.4.27 et `build.catalogue` à `2026.10.26.php.26` ; un build refusé sur une recette 8.4.26 nomme sa correction. |

## 5 septdecies. Disponible depuis v2.62.0 (en production depuis le 2026-10-27)

| Sujet | Ce qui change |
|---|---|
| Services en Python (R-0019.4, EX-05, R-0019.3) | Une app Python, recette simple ou fermée, déclare un service de chaque réservation : PostgreSQL ; MySQL ou MariaDB ; Redis ; Meilisearch ; OpenSearch ; RabbitMQ ; S3 ; LDAP (huit au plus, trois jusqu'à v2.61.2), chaque service décrit avec le volume que sa déclaration nomme (`1Gi` à `20Gi`). L'entrée Python lie chacun (URL, utilisateur, mot de passe ou clé, autorité) et le vérifie avant de lancer l'app, par son protocole ; `local_endpoint` lui ouvre un relais sur 127.0.0.1 qui parle TLS vérifié au serveur, et la variable d'URL du service vise ce relais. |
| MySQL en Python | MySQL 8.4.10 se réserve pour une app Python, par sa norme publiée (le plan ne lisait que les variantes : MariaDB 11.8.9 seul). |
| Corrections | Le relais de l'entrée Python (Redis compris) mène chaque connexion jusqu'à sa fermeture ; l'environnement d'un service lit les valeurs de tout service déclaré. |
| PHP 8.4.27 | La révision de sécurité des recettes PHP (catalogue `2026.10.26.php.26`, section 5 sexdecies) figure au journal de cette version. |

## 5 octodecies. Disponible depuis v2.71.0 (en production depuis le 2026-10-31)

Le plan juge l'arbre que le build produit, pas le seul arbre Git.

| Sujet | Ce qui change |
|---|---|
| PHP : ce que Composer écrit (PR-0129) | `build.php.composer_written` déclare les fichiers et dossiers que l'installation Composer écrit dans l'arbre par ses greffons autorisés (`build.php.composer_plugins`, mode `composer-install-lock-v1`) : le contrôleur frontal et les fichiers de projet qu'un greffon de recettes copie, les ressources des modules qu'un greffon expose sous `public/_resources`. 16 chemins au plus, absents du dépôt, aucun dans un autre. Le plan les tient pour l'arbre (contrôleur frontal, racine web). Le build relève l'arbre avant l'installation et le compare après : une écriture non déclarée, un fichier du dépôt modifié ou retiré, un chemin déclaré absent, un lien hors de l'arbre refusent le build en les nommant ; les chemins déclarés entrent dans l'image avec leur reçu (`/opt/paas-dependencies/composer.written.json`). |
| PHP : page de la racine web | Sans contrôleur frontal déclaré, la racine web porte `index.php` (qui répond aussi aux adresses qui ne nomment aucun fichier), sinon un `index.html` ou le fichier que lit la sonde de santé (`healthcheck.path`), servis sans repli vers PHP. Un fichier écrit au build (`files` rendu au build, `build.php.composer_written`) compte, comme pour `web.front_controller`. |
| PHP : scripts du vendor | Une commande du cycle de vie ou de création de compte peut lancer un binaire qu'un paquet de production du verrou Composer déclare (`bin`), dans son paquet ou par son relais `vendor/bin` (`php vendor/bin/sake db:build`). |
| Node : module lancé (PR-0016) | Le module lancé peut être un fichier que le `paas.xml` rend au build (`files`, `render` build) ou une sortie déclarée du build elle-même (`build.node.outputs`, un fichier). |
| Sites statiques déclarés (PR-0131) | Une recette statique déclarée (runtime `static`) ne lit que sa configuration et le Dockerfile amont déclaré par son empreinte (`build.source_dockerfile`) : le projet à côté du dossier publié, son verrou et ses fichiers de build restent des données ; un `.gitattributes` qui ne transforme aucun fichier est une donnée de la préparation. |
| Corrections | Une recette déclarée répond par le refus exact de son plan (code et détail) au lieu d'un plan automatique non prêt ; le refus d'un fichier qui changerait le build le nomme. v2.71.1 : un projet dont le code vient tout entier de ses paquets Composer porte son source par les chemins de `build.php.composer_written` (l'admission Git le refusait) ; `paas config plan` refuse comme le push un commit sans source ; le refus d'un point d'entrée (`ENV_FILE_ENTRYPOINT_REQUIRED`) nomme l'argument et les formes du runtime ; `build.test.image` est décrit tel qu'il est : les tests tournent sur l'arbre Git, une recette standard dans sa propre image de test. v2.71.2 : un dossier que l'installation Composer crée au-dessus d'un chemin de `build.php.composer_written` ou d'un chemin d'installation d'un paquet (un thème installé dans `themes/<thème>`) n'est plus refusé comme écriture non déclarée (`ENV_PHP_COMPOSER_WRITTEN_UNDECLARED`). |

## 5 novodecies. Disponible depuis v2.72.0 (en production depuis le 2026-11-01)

Le build sans réseau sert ce que le projet télécharge et lance les scripts d'installation déclarés.

| Sujet | Ce qui change |
|---|---|
| Ressources téléchargées par le build (PR-0081) | `assets` déclare chaque ressource que le build télécharge : adresse https, SHA-256 et, au besoin, les en-têtes de la requête. La préparation les acquiert et les vérifie ; pendant le build, sans réseau, un miroir local les sert à leur adresse : dans les recettes pnpm, et en PHP à l'installation Composer des greffons déclarés (`build.php.composer_plugins`). Une adresse non déclarée est refusée et nommée (`ENV_ASSET_UNDECLARED`), un hôte que le build ne peut joindre aussi (`ENV_ASSET_HOST_UNDECLARED`, qui nomme l'hôte). `dest` n'est pas raccordé. |
| pnpm : scripts d'installation (T-05.4) | `build.node.install_scripts` nomme les paquets (`.` pour le projet) dont la plateforme lance elle-même les scripts d'installation, sans réseau et dans l'ordre déclaré, après l'installation qui les a tous ignorés : à la compilation, après l'installation de production et dans les tests. Ce qu'ils téléchargent vient des ressources déclarées. |
| PHP : recettes Symfony Flex (PR-0129) | Symfony Flex installe ses recettes depuis les ressources déclarées ; sans déclaration ni `symfony.lock`, le plan nomme les index à déclarer (`ENV_COMPOSER_FLEX_RECIPES_UNDECLARED`). Une commande du cycle de vie peut lancer un fichier déclaré dans `build.php.composer_written` (`bin/console`). Flex ne les appliquant qu'après `composer update`, la plateforme les installe elle-même depuis v2.73.0 (section 5 vicies). |
| Node : paquets au binaire natif (PR-0063) | Un paquet de production dont le binaire natif ne vient que de son script d'installation est refusé au plan, nommé avec sa version, son script et son binaire (`ENV_NODE_NATIVE_BINARY_UNAVAILABLE`), d'après une caractérisation publiée : `sqlite3` 4 et 5, `@louislam/sqlite3` 15, `sharp` avant 0.33, `bcrypt` 5. `build.node.native_unused` déclare ceux que l'application ne charge pas (npm, pnpm, Yarn classique) ; en pnpm, un paquet dont les scripts sont déclarés est couvert. |
| Node 22 et Node 16 (PR-0017) | Node 22.23.4 et Node 16.20.2 en npm (verrou source) et en Yarn classique, chacun sur sa ligne de catalogue (`node-npm-source-22`, `node-npm-source-16`, `node-yarn-22`, `node-yarn-16`), choisis par la recette déclarée (`build.recipe`) et le catalogue de sa ligne (`build.catalogue`) : section 2. Node 16, sans support de son éditeur depuis le 11/09/2023, est servi avec un avertissement du plan (`build.runtime_end_of_life`) ; son npm (11.19.0) tourne sur Node 22, hors du chemin des scripts, qui tournent sur Node 16. |
| Corrections | v2.72.1 : un plan pnpm qui déclare des ressources (`assets`) ou des scripts d'installation (`build.node.install_scripts`) n'est plus refusé pour sa taille (`ENV_PLAN_LIMIT`) : il voyage compressé, jusqu'à 128 Kio, comme ceux de npm, de Yarn et de Go ; un plan sans ces déclarations est inchangé. v2.72.2 : les scripts déclarés tournent aussi pour un paquet installé comme dépendance d'une dépendance, dans le magasin virtuel de pnpm (le moteur d'un ORM sous son outil en ligne de commande), dans chacune de ses copies installées, une fois chacune. v2.72.3 : un hôte qu'un build pnpm ou PHP sans réseau ne peut joindre est imputé au client et à la clé `assets` (`ENV_ASSET_HOST_UNDECLARED`, qui nomme l'hôte), et non plus à la plateforme. |

## 5 vicies. Disponible depuis v2.73.0 (en production depuis le 2026-11-01)

Les recettes Symfony Flex installées par la plateforme, le verrou npm complété depuis le registre, des refus dits en
entier.

| Sujet | Ce qui change |
|---|---|
| PHP : recettes Symfony Flex (PR-0129) | Avec `symfony/flex` parmi les greffons (`build.php.composer_plugins`), sans `symfony.lock` et avec des ressources déclarées (`assets`), la plateforme installe les recettes Flex juste après l'installation Composer (`composer recipes:install`), sans réseau, depuis les ressources déclarées : ses index, puis les recettes, que le build nomme (`ENV_ASSET_UNDECLARED`). Ce qu'elles écrivent dans l'arbre est nommé jusqu'à sa déclaration dans `build.php.composer_written`. Les fichiers de la racine où Flex tient ses sections (`.env` et ses variantes, `.gitignore`, `Makefile`, `phpunit.xml`, `symfony.lock`) sont mis de côté : l'image garde ceux du dépôt, le journal du build nomme les variables que les recettes ajoutent à un `.env` (jamais leurs valeurs), à déclarer dans `env` ou `secrets` si l'app les lit. Docker n'est jamais configuré. |
| PHP : dossier déclaré | Un dossier déclaré dans `build.php.composer_written` (`public`) tient pour le plan le contrôleur frontal et les scripts des commandes qui s'y trouvent ; le build vérifie après l'installation qu'ils ont été écrits (`ENV_PHP_COMPOSER_WRITTEN_MISSING`). |
| npm : entrée sans `resolved` (F10) | Une entrée du verrou qui porte son `integrity` sans `resolved` est l'archive du registre officiel à son nom et à sa version exacte, vérifiée par cette integrity, et le verrou que npm installe la reçoit ; `ENV_AUTO_NPM_RESOLVED_REQUIRED` ne vise plus que les entrées sans l'un ni l'autre (un instantané du registre les complète). |
| Diagnostics | Le refus d'une préparation est résumé par son code et son détail, et l'extrait du journal donne sa ligne au lieu de la pile Python. Un hôte injoignable dans une recette qui sert les ressources déclarées ne dit plus que la plateforme ne les fournit pas. Le rapport d'une commande du cycle de vie en échec donne les 5 premières lignes et les 15 dernières d'une sortie plus longue (« début et fin de sa sortie ») : le message d'une exception n'est plus perdu. |
| Tests sur l'arbre construit (v2.73.3) | `<tree>built</tree>` dans `build.test` (recette de la plateforme) : les tests tournent dans le dossier de travail de l'image construite et finie, tel qu'il est servi (les fichiers rendus au build, ce qu'écrit l'installation, les dépendances de production), sans rien réinstaller ; `source`, par défaut, garde l'arbre Git préparé. Un export qui échoue fait échouer le build (`ENV_TEST_TREE_EXPORT_FAILED`). |
| Corrections | v2.73.1 : les builds de Node 22 et de Node 16 en npm (verrou source) et en Yarn classique ne s'arrêtent plus à la préparation (`ENV_NPM_RECIPE_REQUIRED`) ; l'installation des recettes Symfony Flex ne lit plus les dépôts Composer du projet (Packagist compris), que l'étape de Flex qui suit les recettes interrogeait sans réseau : un dépôt Composer du projet n'a pas à être déclaré dans `assets`. v2.73.2 : une dépendance npm groupée transitive (marquée `inBundle`, livrée dans l'archive du paquet qui la groupe) n'est plus refusée à la préparation quand le plan l'admet. v2.73.3 : les tests voient l'environnement que déclare leur image de test (le `OPENSSL_CONF` de la chaîne Node 16, `SSL_CERT_FILE`, `GOFLAGS`…) ; des tests qui n'ont pas pu s'exécuter (préparation de la plateforme en échec) sont imputés à la plateforme (`tests_unavailable`), plus au client. v2.73.4 : PHP, un lien de stockage (`storage.links`) dont le chemin est écrit par l'installation Composer (`build.php.composer_written` : `var/`, `files/` des recettes Symfony Flex) remplace ce chemin au build ; il se posait dans le dossier écrit, qui restait celui de l'image. v2.73.5 : pour une app Go ou Node, une étape HTTP du cycle de vie qui attend une redirection (`expect_status` 3xx) lit la réponse même, sans la suivre ; une commande du cycle de vie en échec donne le début et la fin de sa sortie. v2.73.6 : pour une app Node (npm, Yarn, pnpm), une variable de `build.env` qui vaut exactement `{{app.public_url}}` ou `{{app.host}}` reçoit au build l'adresse de l'app, celle de la release, sous tout nom ; `build.secrets` est lu : chaque secret déclaré de l'app est monté en variable d'environnement sur les commandes du build seules, avec la valeur de la release (générée avant le premier build, scellée, fournie, factice déclaré), jamais dans une couche ni dans le plan ; avec l'un ou l'autre, les tests tournent sur l'arbre construit (`build.test.tree` = `built`). v2.73.7 : une app pnpm qui déclare `build.node.runtime_libraries` = `openssl3` (code natif qui charge OpenSSL 3, comme les moteurs de Prisma) sur la recette `node-24.20.0-pnpm-workspace-v3` du catalogue `2026.11.01.node-libraries.4` est servie par l'image minimale avec OpenSSL 3 (libssl3 3.0.22 de l'archive de sécurité de Debian), rien n'étant copié au build. v2.73.8 : l'export de l'arbre construit pour les tests (`build.test.tree` = `built`) est borné à 600 s (au-delà, le build échoue, nommé), et les étapes d'un build s'adressent au même démon BuildKit. v2.73.9 : en pnpm, l'arbre servi garde les liens de l'arbre de build dont il a déjà la cible : une dépendance de développement que la production installe aussi, que le code construit importe depuis le projet (Next.js et `prettier`), n'arrête plus l'app à son lancement. v2.73.10 : l'arbre construit des tests (`build.test.tree` = `built`) est extrait du registre par l'empreinte de l'image, sans démon BuildKit (toujours borné à 600 s). v2.73.11 : une app Node sans processus web (un worker sondé par sa commande, ou des crons seuls) est servie en npm et en pnpm, sans port ; jusque-là refusée au plan (`ENV_TECHNICAL_NODE_PORT`). v2.73.12 : `paas logs` montre les exécutions d'un cron, et `--process` trouve un processus par son nom même quand la plateforme le déploie sous son type (le cron ou le worker d'une app sans processus web). v2.73.13 : la recette `python-3.14.10-wolfi-v1` (catalogue `2026.11.02.python.1`) sert la ligne Python 3.14, ses étiquettes de roues mesurées dans sa chaîne de build, où se fait la préparation ; la recette `python-3.12.16-wolfi-v1` sur des images révisées (catalogue `2026.11.02.python.2`), sa chaîne avec les en-têtes des bibliothèques d'images ; un processus Python peut nommer un lanceur que l'app déclare ; `build.python.dependency_manager` pip sans `requirements.txt` produit la liste. v2.73.14 : ce lanceur passe la réception du push d'une configuration déclarée ; une liste produite à côté d'un `uv.lock` sert le gestionnaire déclaré. v2.73.15 : un lien de stockage Node sur un dossier que l'arbre livre n'arrête plus le build (EXDEV). v2.73.16 : une requête de l'installation HTTP PHP attend le délai déclaré, au lieu de 30 s. v2.73.17 : une étape juge la redirection qu'elle attend. v2.73.18 : un démarrage que l'entrée de la plateforme refuse le dit (son code et ce qu'il nomme) ; un POST dont le formulaire part ailleurs indique `direct` ; `lifecycle.install` et `lifecycle.install_http` se déclarent ensemble en PHP. |

## 5 unvicies. Disponible de v2.74.4 à v2.74.16 (en production depuis le 2026-11-03)

Ce qui manquait aux dernières apps : Go et son code généré, les verrous npm et pnpm tels que l'amont les écrit, les modules natifs en npm et en Yarn, Node 14 et 16 pour les vieux frontaux, les grandes images.

| Sujet | Ce qui change |
|---|---|
| Go | Les étapes déclarées qui génèrent du code (`go run`, `templ generate`) tournent avec les modules vérifiés, `go.mod` et `go.sum` en lecture seule, puis l'étage refait `go mod vendor`. Un module que rien n'importe n'a plus à figurer dans `go.sum` par son contenu ; un module sans `require` n'a ni `go.sum` ni vendor à fournir. Un frontend sur un autre Node que celui de la recette (`build.node.version`) n'est pas reconstruit pour les tests |
| pnpm | Une archive de commit GitHub ou une archive https épinglée par son SHA-512 s'acquiert et s'installe hors réseau ; un nom de paquet en majuscules passe ; limites nommées (256 Mio par paquet, 1 Gio décompressé, 2 Gio en tout) ; une étape dans le dossier d'un membre du workspace lit les programmes de ses scripts chez ce membre ; un verrou peut porter le SHA-1 exact qu'enregistre un ancien paquet du registre |
| `build.node.runtime_dependencies` (pnpm) | Comme en npm : les dépendances de développement qu'un processus servi lit (la CLI d'une migration, `prisma migrate deploy`) sont installées avec la production, avec ce dont elles dépendent ; chaque nom est une dépendance de développement d'un membre installé (`ENV_PNPM_RUNTIME_DEPENDENCY_UNDECLARED`) |
| npm : verrous | Un verrou dont des paquets n'ont ni `resolved` ni `integrity` est complété une fois par la plateforme (`paas/dependencies/package-lock.json`, à ses versions), sans instantané publié par application ; un projet qui groupe ses propres dépendances (`bundleDependencies` à sa racine) est admis |
| npm et Yarn : modules natifs | `build.node.install_scripts` et `assets`, comme en pnpm : les scripts déclarés tournent après l'installation hors réseau, sous le miroir des ressources déclarées (sqlite3, sharp, bcrypt). En PHP aussi, pour le frontal (`build.frontend.mode = build-node-v1`) |
| `build.node.runtime_tools` (npm) | `npx` : l'image reçoit un `npx` qui lance un exécutable des dépendances installées, celles de `runtime_dependencies` comprises, et ne télécharge rien |
| Node 14 et 16 | La ligne `node-npm-source-14` (`node-14.21.3-npm-source-v2`), pour ce qu'aucun Node récent ne construit (node-sass 4) ; Node 14 n'a plus de support : le catalogue le dit, et la porte CVE des applications reste. Le frontal npm d'une recette PHP ou Go se construit sur le Node majeur que nomme `build.node.version` |
| `build.steps` | Une étape peut lancer `touch` sur un chemin de l'arbre : un fichier vide que le build attend et que l'amont demande de créer (`.env.production`) |
| Python | Une construction depuis les sources est réparée pour la glibc mesurée de l'image (`manylinux_2_44`) ; un source C ancien que GCC 14 refuse se construit avec `CFLAGS = -fpermissive` dans `build.python.source_builds[].env` ; le nom et la version de l'application sont enregistrés (`importlib.metadata`) ; catalogue `2026.11.03.python.3` : en-têtes d'OpenLDAP et de SASL ; une liste de plusieurs centaines de paquets tient dans le plan (`ENV_PLAN_TRANSPORT_LIMIT`) |
| Sites Node | `build.static.publish_root` peut nommer un dossier que le framework cache (`.output/public`, `.vitepress/dist`) |
| `build.resources` | `cpu` et `memory` disent ce dont un build a besoin : admis jusqu'à 8 CPU et 24 Gio, ce que le constructeur partagé offre à un build, refusés au plan au-delà (`ENV_BUILD_RESOURCES_BEYOND_BUILDER`) ; rien n'est réservé |
| `build.test.tree` | Le plan nomme le fichier rendu au build que lit un test de l'arbre Git (`ENV_TEST_TREE_RENDERED_FILE`) ou que déclare une liste du build (`ENV_BUILD_OUTPUT_RENDERED`) |
| `healthcheck.type = tcp` | Un processus web se sonde par son port : une app entièrement derrière une authentification répond 401 à toute sonde HTTP |
| PHP : installation | Le serveur privé d'une installation HTTP sert un `build.php.front_controller` placé sous la racine comme la production ; il envoie `User-Agent` et `Accept`, comme un navigateur ; le formulaire d'un compte supplémentaire déjà créé n'est plus rejoué quand les contrôles `ready` prouvent le résultat ; une réponse 5xx ou vide montre ce que le PHP a écrit, le message d'une erreur fatale compris ; un client du relais MySQL (`local_endpoint`) ne reçoit plus `MYSQL_SSL_CA` ; une commande du cycle de vie peut lancer un script que le paas.xml rend au build (`files`) |
| MySQL réservé | Le mot de passe d'application d'une réservation nouvelle tient en 32 caractères (128 bits aléatoires) : le formulaire d'un ancien installateur qui s'arrête là le lit ; une réservation qui existe garde le sien |
| `source.limits.tree_entries` | Jusqu'à 200 000 entrées |
| API | `GET /v1/apps/{id}?include_deleted=true` lit une app de la corbeille par son identifiant, dans le tenant de l'appelant |
| Plateforme | Le plan d'un grand monorepo pnpm passe de 36 s à 1 s, et le plan de contrôle répond pendant qu'il planifie ; le constructeur offre 8 CPU et 24 Gio ; le SBOM d'une image de plusieurs centaines de milliers de fichiers ne dépasse plus le délai de sa tâche (syft 1.56.0, 3 minutes au lieu de plus d'une heure) ; une tâche qui échoue après la construction de l'image n'est plus lue dans le journal de cette construction |

## 5 duovicies. Disponible de v2.74.17 à v2.74.21 (en production depuis le 2026-11-03)

Les derniers manques des apps du relevé, et les diagnostics que le rejeu de la campagne WordPress a encore trouvés.

| Sujet | Ce qui change |
|---|---|
| Go | Catalogues `2026.11.03.go.12` et `2026.11.03.go126.4` : l'image d'exécution d'une recette cgo porte libstdc++ |
| `storage.removable` (PHP) | Un dossier de l'arbre que l'application supprime elle-même (son `install/` une fois installée), remis au service |
| Python simple | Tous les programmes que déclare le projet (`[project.scripts]`) ont leur lanceur ; une app qui ne déclare ni variable, ni secret, ni cycle de vie démarre et reçoit son adresse |
| MariaDB | Le relais local de `services.<nom>.local_endpoint` sert MariaDB comme MySQL, en clair sur 127.0.0.1, en Node et en Go |
| Node et Go (paas-entry) | `lifecycle.*.stdin_template` et `lifecycle.*.env` ; un compte supplémentaire par commande native (`accounts.create`), son mot de passe sur l'entrée, jamais dans ses arguments ; la première exécution en échec gardée à côté de la dernière |
| PHP : installation | Un POST relu poste ce qu'un navigateur envoie du formulaire (champs texte, cases, options) ; une installation jamais finie accepte un nouveau compte initial ; `lifecycle.interrupted` `restart` et `refuse` ; un compte n'est inscrit au journal qu'avec une preuve ; un compte peut poster du JSON directement (`direct` avec `json`) |
| `paas config plan` | Code de sortie 3 quand le seul refus est une liste de dépendances à produire ; un `paas.xml` pas encore commité est planifié comme le push le trouvera ; une préparation des tests de plus de 8 Kio est refusée (`ENV_TEST_SETUP_LIMIT`, voie : `build.test.tree built`) |
| pnpm sous turbo | Le pnpm relancé reste sur la version servie, même en mode strict ; `--env-mode=loose` reste nécessaire pour les variables du build et les ressources déclarées (`assets`) |
| Refus | Chaque clé refusée est nommée, la clé absente une seule fois ; une clé qu'une recette n'exécute pas dit quoi faire ; une valeur scellée sous un autre nom donne la commande pour la sceller de nouveau ; une bibliothèque que l'image n'a pas est nommée (`runtime.library.<nom>`) |
| Statut d'une app | `running` dit qu'elle sert une release : sans release servie, `error` après un échec, `pending` jusque-là. Des tests sans résultat sont à la charge de la plateforme (`tests_unavailable`) |
| Branches | Seule la branche de livraison de l'app se construit et se déploie |

## 5 tervicies. Disponible de v2.74.22 à v2.74.27 (en production depuis le 2026-11-04)

Rust, et ce que la vérification complète d'un clone de la release a trouvé.

| Sujet | Ce qui change |
|---|---|
| Rust | `build.runtime` rust, recette `rust-1.99.1-v1`, catalogue `2026.11.04.rust.1` : construit depuis le `Cargo.lock`, sans réseau (`cargo vendor --locked` à la préparation, chaque empreinte vérifiée, puis `cargo build --release --locked --offline`). `build.rust` : `toolchain` (une version de Rust 1 jusqu'à celle de la recette), `binaries`, `features`, `default_features`, `package`, `root` |
| Rust : ce qui tourne | Chaque binaire en `/app/<nom>` ; cycle de vie, comptes par commande ou par HTTP et services par le moteur de la plateforme, comme en Go ; `cargo test` hors réseau sur les mêmes paquets. Image servie : glibc 2.44, libstdc++, OpenSSL 3, SQLite, zlib, zstd, lz4, libsodium, libpq |
| C et C++ (v2.74.33, EX-08.1) | `build.runtime` native, recette `c-gcc-16.2.0-v1`, catalogue `2026.11.04.c.2` : `build.native.system` (autotools, cmake, meson, make), `root`, `configure`, `build`, `install` ; construit sans réseau par le système du projet, GCC 16 ; installé sous `/app` sur un système glibc 2.44 |
| .NET (v2.74.39, R-0027.2) | `build.runtime` dotnet, recette `dotnet-10.0.114-v1`, catalogue `2026.11.04.dotnet.1` : `build.dotnet.project`, `framework`, `properties`, `sources` ; la plateforme produit la liste NuGet (`paas/dependencies/nuget.lock.json`, chaque paquet avec son SHA-512) ; restauration et publication sans réseau ; `net6.0` à `net9.0` sur le runtime 10 ; v2.74.42 : le frontal (`frontend`, `frontend_target`, `build.node`, npm ou Yarn classique), une publication par une cible du projet (`msbuild_target`, `output`), `runtime.packages` |
| Elixir (v2.74.51, R-0027.5) | `build.runtime` elixir, recette `mix-1.19.5-v1`, catalogue `2026.11.05.mix.1` : `build.elixir.root`, `mix_env`, `release`, `tasks`, `frontend`, `frontend_target` ; les dépendances s'installent sans réseau depuis le `mix.lock`, chaque paquet Hex vérifié par son empreinte, chaque dépendance Git à son commit ; la release est servie ; `runtime.packages` s'y installe |
| Perl (v2.74.49, EX-08.2) | `build.runtime` perl, recette `perl-5.44.0-v1`, catalogue `2026.11.05.perl.2` : `build.perl.root`, `without_features`, `archives`, `replace` (une distribution de la snapshot par une autre version) ; les modules s'installent dans `local/` sans réseau, depuis le `cpanfile.snapshot`, chaque distribution vérifiée par le `CHECKSUMS` de son auteur ; sans `DBD::Pg` ni `DBD::mysql` ; `runtime.packages` s'y installe |
| Bun (v2.74.48, R-0017.2) | `build.runtime` bun, recette `bun-1.4.4-v1`, catalogue `2026.11.05.bun.1` : `build.bun.root`, `build_script`, `development` ; Bun installe depuis le `bun.lock` de l'arbre, chaque paquet vérifié, sans script ; le build tourne sans réseau ; l'image servie porte Bun et Node 24 ; `runtime.packages` s'y installe |
| Java (v2.74.45, R-0027.3) | `build.runtime` jvm, recettes `java-17.0.21-v1`, `java-21.0.13-v1`, `java-25.0.5-v1`, catalogue `2026.11.04.java.1` : `build.jvm.build_tool` (maven, gradle ou, v2.81.45, ant avec Ivy), `artifact`, `root`, `goals`, `properties`, `profiles`, `modules` ; la plateforme produit la liste de ses artefacts (`paas/dependencies/maven.lock.json`, chaque fichier avec son SHA-256) ; le build tourne sans réseau ; le frontal se déclare par `frontend`, `frontend_target` et `build.node` (npm ou Yarn classique) ; `runtime.packages` s'installe sur l'image Java |
| C et C++ : bibliothèques | `build.native.libraries` : 117 noms publiés par la recette, chacun épinglé, en-têtes au build ; ce que le programme lie est installé dans l'image servie depuis la même source signée, lu par le scan et le SBOM ; un nom hors de la liste est refusé au plan, avec la liste ; libkiwix, libzim et libtorrent-rasterbar n'y sont pas |
| Arbre du commit | Un arbre sous le plafond de 200 000 entrées est lu en entier, avec ses dossiers (400 000 entrées) ; les messages donnent ce plafond |
| Sondes | Un processus que sa sonde en échec fait redémarrer et qui s'arrête proprement (code 0) est décrit par sa sonde, plus par « s'arrête sans erreur » |

## 5 quatervicies. Disponible depuis v2.74.28 (en production depuis le 2026-11-04)

Les paquets système.

| Sujet | Ce qui change |
|---|---|
| `runtime.packages` | `<runtime><packages><item>ffmpeg</item></packages></runtime>` : un nom de la liste publiée, ou `nom=version` si c'est la version publiée. Installés sans réseau, depuis l'index signé de la distribution, par l'étape de finition de l'image : le scan, le SBOM et la signature les voient comme tout paquet de l'image. Un nom hors de la liste : `ENV_RUNTIME_PACKAGE_UNPUBLISHED`, qui donne la liste |
| Images qui en reçoivent | Wolfi : Python 3.12 et 3.14, Go, Ruby, Rust, Elixir, composition, Node ; Alpine : PHP, statique. Une app Node sur image minimale est servie par le même Node sur Wolfi, un programme Go statique par l'image Go de Wolfi (v2.74.29) ; la recette et le build ne changent pas. Une autre image sans gestionnaire de paquets : `ENV_RUNTIME_PACKAGES_RECIPE` |
| La liste | Une ligne du magasin des catalogues (`runtime-packages`), pas du code : une révision de sécurité est une publication, que le build suivant lit. Ce que l'image porte déjà n'est pas réinstallé |
| Limite | Les paquets sont dans l'image servie, pas dans l'image de test : `build.test.command` ne les trouve pas |

## 5 quinvicies. Disponible depuis v2.74.30 (en production depuis le 2026-11-04)

Les ports autres que le web.

| Sujet | Ce qui change |
|---|---|
| `tcp_ports` | `<tcp_ports><item><name>irc</name><port>6667</port></item></tcp_ports>` : raccordé sur toutes les recettes, Dockerfile compris. `target_port` : le port du conteneur, le même par défaut. `protocol` : `tcp` ou `udp`. `process` : le processus qui écoute, `web` par défaut |
| Ouverture | Chaque déploiement enregistre ce qu'il déclare ; seul un port que l'opérateur a approuvé pour cette app s'ouvre. `paas apps info` dit `awaiting_approval`, puis `open` et l'adresse |
| Adresse | Une adresse partagée, un port pour une app. Une adresse propre à l'app, sur décision de l'opérateur, si elle doit écouter sur un port standard déjà pris. L'app voit l'adresse d'un nœud du cluster, pas celle de son client |
| Limites | Au-dessous de 1024 : 25, 110, 143, 465, 587, 993, 995. Pas encore de proxy par protocole : deux apps ne partagent pas un port sur l'adresse partagée, quel que soit le nom demandé |

## 5 sexvicies. Fonctions (API `/v1/functions`), v2.76.0 (en production depuis v2.81.0, le 2026-11-09)

Une fonction lance, à la demande, une commande de l'image prouvée d'une app, dans une microVM (Kata Containers, Cloud
Hypervisor) sur un nœud de travail. Chaque appel a son entrée, son résultat et son issue. Elle n'est pas déclarée dans
le `paas.xml` : elle se crée par l'API ou par `paas functions`.

| Sujet | Ce qui change |
|---|---|
| Créer | `POST /v1/functions`. Champs : `app_id` et `build_id` (un build prouvé d'une app du tenant) ; `name` (unique parmi les fonctions en service) ; `command` (argv ; absent : celle de l'image) ; `memory` (64Mi à 64Gi) ; `cpu` (1 à 16) ; `timeout_seconds` (1 à 3600) ; `max_concurrency` (1 à 100). Un GPU qu'aucun nœud n'offre est refusé (`function_gpu_unavailable`) |
| Appeler | `POST /v1/functions/{id}/invoke` (ou `spawn`, ou `map` pour une liste), avec `input` (JSON, 64 Kio au plus). La réponse est immédiate (`pending`). Au-delà de `max_concurrency` appels en cours : `function_concurrency_limit` |
| Contrat de la commande | L'utilisateur est 65532. L'entrée est dans `PAAS_INPUT`. Le résultat s'écrit dans le fichier `PAAS_OUTPUT_FILE` (1 Mio au plus). Les sorties standard et d'erreur forment le journal. Réseau : la résolution DNS et le port 8080 des services de la plateforme, rien d'autre |
| Suivre | `GET /v1/functions/{id}/invocations/{inv}` donne `phase` (`pending`, `running`, `succeeded`, `failed`, `cancelled`), `reason` et `responsibility` (Cust ou Paas), `exit_code`, `started_at`, `finished_at` et `duration_seconds`. Une fois l'appel réussi, il donne aussi `output` pendant 24 h (texte, ou base64 selon `output_encoding`). `DELETE` annule un appel en cours. `…/logs` donne le journal |
| Raisons | Cust : `FUNCTION_EXIT_NONZERO`, `FUNCTION_MEMORY_EXCEEDED`, `FUNCTION_TIMEOUT`, `FUNCTION_OUTPUT_TOO_LARGE`, `FUNCTION_CANCELLED`, `FUNCTION_DELETED`. Paas : `FUNCTION_RUNTIME_UNAVAILABLE` (aucun nœud ne porte le moteur, ou il ne crée pas la microVM), `FUNCTION_UNSCHEDULABLE`, `FUNCTION_IMAGE_UNAVAILABLE`, `FUNCTION_START_FAILED`, `FUNCTION_NOT_STARTED`, `FUNCTION_OUTPUT_UNREADABLE`, `FUNCTION_JOB_LOST` |
| Installation | Profil `functions` : le moteur sur chaque nœud de travail (KVM requis) |

## 5 septvicies. Courrier réel, v2.78.1 (en production depuis v2.81.0, le 2026-11-09)

Le relais de courrier de la plateforme, et le serveur de courrier d'une app.

| Sujet | Ce qui change |
|---|---|
| Envoi | `services.<nom>` `smtp`, `provider` `shared`, `mode` `relay` : le relais de la plateforme remet les messages aux serveurs des destinataires, signés en DKIM pour le domaine de la plateforme. Liés : `host`, `port`, `user`, `password`, `url`, `from`, `encryption`. Servi aux apps que paas-entry lance (Go, Rust, C et C++, .NET, Java, Bun, Perl, Lua, Erlang, Elixir, Crystal, Haskell, Racket, Objective-C, Node avec pnpm ou avec un service) |
| Compte | Créé au premier déploiement qui déclare le relais, gardé ensuite, retiré avec l'app. L'expéditeur `<sous-domaine de l'app>@<domaine de la plateforme>` est imposé, à l'enveloppe comme à l'en-tête `From`. Une limite de destinataires par heure ; au-delà, un refus temporaire |
| Sans relais | `mail_relay_unavailable` (Paas) : l'installation n'en a pas. Le mode `capture` reste servi |
| Serveur de l'app | Sur une adresse propre (`--dedicated`), `externalTrafficPolicy` est `Local` : l'app lit l'adresse de son client ; le processus qui écoute est placé sur le nœud qui annonce l'adresse. Port 25 ouvert : `paas apps info` donne les enregistrements à poser (A, MX, SPF ; le PTR chez le fournisseur de l'adresse) |
| Limites | Un seul domaine d'expédition, celui de la plateforme. PHP, Python et Ruby gardent la capture |

## 5 octovicies. Boîte IMAP et port 53, v2.78.2 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Boîte IMAP | `services.<nom>` `imap` (Dovecot 2.4.5) : réservée pour l'app, TLS vérifié, un compte `app`, son volume ; liés : `url` (`imaps://…:31993`), `host`, `port`, `user`, `password` ; relais en clair sur 127.0.0.1 (`local_endpoint`). Apps lancées par paas-entry, PHP et Python ; pas Ruby |
| Limite | La boîte ne reçoit rien d'Internet : une boîte existante chez un fournisseur se lit par son adresse et ses identifiants en `secrets.*` |
| Port 53 | `tcp_ports` admet 53 (DNS), en TCP et en UDP, sous l'approbation de l'opérateur ; une adresse propre si une autre app le tient |

## 5 novovicies. Ports : adresse privée et routage TLS, v2.78.3 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Adresse privée | Un port approuvé s'ouvre par défaut sur l'adresse privée de l'installation (le réseau privé de ses nœuds, non routé sur Internet) ; sur l'adresse publique sur décision de l'opérateur. `paas apps info` dit `(private)` ou `(public)` |
| Plusieurs apps sur un port | `tcp_ports[].route` `sni` : un protocole en TLS dès le premier octet (IMAPS, SMTPS, POP3S, LDAPS, MQTT ou AMQP sur TLS) se partage sur un port de l'adresse ; le routeur TLS de la plateforme mène chaque connexion à l'app qui tient le nom demandé (son hôte de la plateforme, ses domaines vérifiés), sans déchiffrer. Port inférieur à 10000 |
| Limites | SSH et les protocoles sans nom gardent un port propre à l'app ; le MX de la plateforme pour le courrier entrant, le proxy IMAP et POP par identifiant et le proxy SSH par nom d'utilisateur ne sont pas dans cette version |

## 5 tricies. Plusieurs ports HTTP et WebSocket, v2.78.4 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Frontal du conteneur web | `web.front` : le port que sert la plateforme (`listen`) mène chaque requête, par le préfixe de son chemin, au processus web ou à un worker de son conteneur (`mode = in-process`), sur son port déclaré ou sur `routes[].port` ; un chemin qu'aucune route ne prend va au processus web. Servi par paas-entry (Go, Node, PHP et les autres runtimes qu'il lance) |
| WebSocket | `routes[].websocket` : la bascule de protocole passe vers ce processus ; une route sans lui ne la passe pas ; un chemin qu'aucune route ne prend la passe au processus web, comme sans frontal |
| Origines nommées | `http_endpoints` sur n'importe quel port du conteneur web (1024 ou plus), pour toute recette qui lance son processus web ; jusqu'en v2.78.3, la recette npm seule et le port du web seul |
| Port d'un worker du conteneur | Déclaré, il s'expose par une route du frontal ou une origine nommée |
| Limites | Ni Ruby, ni Python, ni site publié, ni processus dans son propre pod ; jusqu'en v2.81.33, la plateforme ne servait pas elle-même un dossier construit à côté d'un processus (un SPA était servi par le processus web) : elle le sert depuis v2.81.34 (section 5 septricies) |

## 5 untricies. Courrier entrant et IMAP/POP partagés, v2.78.5 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| MX de la plateforme | `tcp_ports[].route` `mx` (port 25) : la plateforme reçoit le courrier des domaines vérifiés de l'app sur son adresse publique partagée, vérifie chaque destinataire auprès du serveur de l'app et le lui remet ; tout autre domaine est refusé |
| IMAP et POP partagés | `route` `login` (IMAP 143, POP3 110) : STARTTLS exigé, puis la connexion va à l'app qui tient le domaine de l'identifiant (`compte@domaine`) ; les clients se connectent à l'hôte entrant de la plateforme |
| `paas apps info` | Un port routé dit sa route et, pour `mx` et `login`, l'enregistrement MX ou le serveur que ses clients utilisent |
| Limites | SSH garde un port propre par app ; le serveur de l'app voit le MX ou le proxy de la plateforme comme pair |

## 5 duotricies. GPU, v2.79.1 (en production depuis v2.81.0, le 2026-11-09 ; sans nœud GPU)

| Sujet | Ce qui change |
|---|---|
| `resources.gpu` | Raccordé : une classe (`h100_80gb`, `a100_80gb`, `a100_40gb`, `l40s`, `rtx4090`) et un nombre de GPU par pod du processus web ; placés sur un nœud de la classe avec la classe d'exécution NVIDIA |
| PyTorch pour CUDA | `build.python.wheel_profile` `pytorch-cuda` : PyTorch construit pour CUDA et ses bibliothèques, depuis la liste de l'app ; demande `resources.gpu` |
| Sans GPU dans le cluster | L'app est construite, scannée, signée ; son déploiement est refusé par son nom (`N0_GPU_UNAVAILABLE`), la version en place reste servie |
| Limites | Pas de quota de GPU par tenant ; seuls les pods du processus web reçoivent des GPU ; aucune vérification sur un GPU avant l'arrivée du serveur |

## 5 tritricies. Modèles dans l'image, v2.79.2 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Fichiers posés dans l'arbre | `assets[].dest` raccordé dans la recette Python simple : chaque fichier (adresse, SHA-256) téléchargé avant le build, vérifié et posé à sa destination ; l'image le porte, rien n'est téléchargé au démarrage |
| Bornes | 2 Gio par fichier, 8 Gio en tout, 30 minutes |
| Limites | Les autres recettes gardent `dest` non raccordé ; l'inférence comme service vient en v2.79.5 |

## 5 quatertricies. Plusieurs conteneurs, v2.79.3 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Images par processus | `processes[].build` (recette ou Dockerfile, ses tests, `root`) : une image par processus, construite depuis le même commit, testée, scannée, signée ; la release attend toutes les images ; le retour arrière les restaure |
| Réseau privé de l'app | Un worker sert les autres processus sur son port (Service interne, jamais publié) ; adresse par `{{process.<nom>.host}}`, `.port`, `.url` et `PAAS_PROCESS_<NOM>_*` ; le frontal y mène |
| App construite par son Dockerfile | Workers, crons, jobs et releases à côté du web ; volumes ; capacités Linux ; variables et secrets appliqués à la release |
| Limites | Les fichiers déclarés et le cycle de vie restent ceux de l'image du web |

## 5 quintricies. memcached, PostgreSQL 17 et sauvegardes des bases, v2.79.4 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| PostgreSQL 17 | `services.<nom>` `postgresql` `version` 17 : sa base réservée, ses extensions (celles de 16, à leurs versions de 17 : `ltree` 1.3, pgvector 0.8.7) ; PostGIS sur 16 seulement ; une base garde sa version (passer à 17 = migrer ses données) |
| Sauvegardes | Une base PostgreSQL d'un plan payant : une sauvegarde complète par jour et ses journaux archivés, 7 jours (`standard`, `business`) ou 35 avec restauration à un instant (`pro`, `enterprise`) ; `paas addons info` dit le niveau et la dernière sauvegarde |
| memcached | `services.<nom>` `memcached` (1.6.45) : réservé pour l'app, TLS vérifié, un compte `app` et son mot de passe, 192 Mio d'objets ; liés : `url` (`memcached://…:11211`), `host`, `port`, `user`, `password` ; relais en clair sur 127.0.0.1 (`local_endpoint`), qui s'authentifie pour chaque connexion. Apps lancées par paas-entry, PHP et Python ; pas Ruby |
| Limites | Le protocole texte seulement (memcached refuse le binaire et SASL) ; un cache en mémoire, perdu à un redémarrage |

## 5 sextricies. Inférence privée, v2.79.5 (en production depuis v2.81.0, le 2026-11-09)

| Sujet | Ce qui change |
|---|---|
| Déclaration | `services.<nom>` `inference` (0.40.15), `provider` dedicated, `tls` required, `storage`, `ca_file`, et `model` qui nomme un asset : `name` (minuscules, chiffres, `_`, `.`, `-`), `url` (https) et `sha256` d'un fichier GGUF, sans `dest` ni `headers` |
| Service | Ollama sur le processeur (4 Gio, 1 à 4 processeurs) : il acquiert le modèle à son premier démarrage (une heure au plus), vérifie son SHA-256, le garde et le charge ; TLS vérifié et une clé ; l'API compatible OpenAI sous `/v1` et les routes d'inférence d'Ollama ; ni pull, ni create, ni delete |
| Liaison | `url` (`https://…:11434/v1`), `host`, `port`, `password` (la clé), `model` (`<nom>:latest`) ; INFERENCE_URL, INFERENCE_API_KEY, INFERENCE_MODEL, INFERENCE_SSL_CA ; relais en clair sur 127.0.0.1 (`local_endpoint`), la clé à envoyer. Apps lancées par paas-entry, PHP et Python ; pas Ruby |
| Limites | Un modèle par service, pour la vie de la réservation (un autre modèle : un autre service) ; le volume le contient une fois ; un modèle à la mesure de 4 Gio de mémoire |

## 5 septricies. Corrections et ajouts de v2.81.1 à v2.81.68 (en production du 2026-11-09 au 2026-11-11)

La recette de v2.81.0 sur des apps réelles : chaque défaut trouvé est corrigé par une version, publiée et déployée.

| Sujet | Ce qui change |
|---|---|
| Un dossier servi par le frontal (v2.81.34, EX-13) | Une route de `web.front` sert un dossier au lieu d'un processus : `root` (à la place de `upstream`), un chemin absolu de l'image sous `/app`, hors des volumes (un site construit, une sortie du build), ou un dossier d'un volume déclaré (des fichiers que l'app écrit, servis en bac à sable : `Content-Security-Policy: sandbox`). `fallback` : la page que reçoit une navigation qu'aucun fichier ne sert (celle d'une application monopage, `index.html`) ; absente du dossier au démarrage, le frontal ne démarre pas (`FRONT_FALLBACK_MISSING`). GET et HEAD, `ETag` et `Last-Modified`, plages (`Range`) ; ni liste de dossier ni fichier caché (`.well-known` est servi) ; `Cache-Control: no-cache` sur le HTML et la page de repli. Une route `root` n'a ni `port` ni `websocket` |
| Crons suspendus et repris (v2.81.32, EX-03) | `paas scale <cron> 0` suspend un cron : plus aucune exécution ; `paas scale <cron> 1` le reprend, et une exécution manquée depuis moins de 10 minutes part aussitôt ; un autre nombre est refusé. `paas ps` liste les crons, avec leur planning et leur état (planifié, en cours, suspendu). Une app faite seulement de crons, tous suspendus, est `scaled-zero` |
| Une valeur fournie atteint la release en service (v2.81.35) | `paas secrets provide` sur une app déjà servie rend de nouveau ses variables et ses fichiers et redémarre ses processus ; un cron la lit à sa prochaine exécution. La réponse dit où la valeur est allée. Jusqu'en v2.81.34, elle attendait le déploiement suivant |
| App Python sans processus web (v2.81.27 à v2.81.29, EX-03) | La recette Python simple sert une app dont le premier processus est un worker (sans port, sondé par sa commande ou un port TCP local) ou un cron (son CronJob le lance à chaque exécution). Ce cron monte les volumes de l'app ; chaque release remplace son CronJob entier, sa suspension gardée. Ruby et le Python fermé sans processus web restent refusés par leur nom |
| Python : un arbre sans liste de dépendances (v2.81.31, EX-23) | Les paquets de `build.python.additional_packages` d'un arbre qui n'a ni `requirements.txt`, ni `pyproject.toml`, ni `setup.cfg` deviennent la liste que la plateforme produit |
| Relais IMAP sur 143 (v2.81.30, R-0028.3) | Le relais local d'une boîte IMAP (`services.<nom>.local_endpoint.port`) peut écouter sur 143, le port du protocole, pour un outil qui vise `127.0.0.1:143` ; un autre port sous 1025 reste refusé |
| pnpm : `updateConfig` (v2.81.33) | `pnpm-workspace.yaml` peut porter `updateConfig`, que seuls `pnpm update` et `pnpm outdated` lisent |
| Lignes de langages de v2.77 (v2.81.8 à v2.81.22) | Les images et catalogues de Lua, Erlang/OTP, Crystal, Haskell, Racket, Objective-C, emscripten et Dart/Flutter sont construits et publiés ; leurs plans voyagent au budget élargi (v2.81.12). Dart : `build.dart.hook_defines`, les `hooks.user_defines` des hooks de build du verrou, écrits dans la copie de build (la SQLite du système pour `sqlite3`, sans téléchargement, v2.81.16) ; le build Flutter sans réseau de bout en bout (étapes de génération, `--no-pub`, `--no-example`), ses tests lancés depuis une copie du SDK. Crystal : `build.crystal.git_branch`, le dépôt Git du commit que lisent des macros de compilation (v2.81.13). Haskell : les cibles construites en place ; l'image d'exécution porte la commande `openssl` |
| C et C++ (v2.81.24 à v2.81.26) | Catalogue c.5 : conflits mesurés sur les paquets, paquets CMake complets ; l'image servie porte les pilotes SQL de Qt 5 et les jeux de caractères de glibc (`iconv`) |
| Site statique (v2.81.11) | static.2 : le serveur nginx révisé (musl et zlib corrigés), sans faille HIGH ni CRITICAL |
| Ports privés (v2.81.23) | L'adresse privée des ports des apps n'est annoncée que sur l'interface privée des nœuds (`PRIVATE_NETWORK_INTERFACE`, contrat du site) |
| PHP dans les étapes de build (v2.81.36, PR-0033) | Dans l'étape Node qu'une recette PHP joue après Composer (`build.frontend.after_composer`), une étape de `build.steps` lance le PHP de la recette : `php [-d NOM=VALEUR]… <script de l'arbre> [arguments]` (la génération des actifs d'un Symfony : `bin/console mautic:assets:generate`), sans réseau ; ailleurs, refusée (`ENV_NODE_STEP_PHP`). Le PHP du build fait confiance au miroir des ressources déclarées (v2.81.37 : Dart Sass d'un sass-bundle) |
| Montées Composer déclarées (v2.81.38 à v2.81.40) | `build.php.composer_updates` révise le verrou d'un `composer.json` qui déclare des dépôts Git (`vcs`, `git`, `github`, `gitlab`) ou des dossiers (`path`) : leurs paquets restent tels que verrouillés, et la montée de l'un d'eux est refusée par son nom ; la révision ne bloque plus sur les avis de sécurité (le scan de la plateforme reste la barrière) ; l'app est planifiée sur le verrou révisé |
| MariaDB par le relais PHP (v2.81.41, EX-06) | `services.<nom>.local_endpoint` d'un service MariaDB d'une app PHP : un client qui n'ouvre jamais TLS joint MariaDB en clair sur 127.0.0.1, le relais parle TLS vérifié au serveur (Movim 0.35.5 sur MariaDB 11.8.9) |
| Copie de stockage d'un fichier rendu au build (v2.81.41) | En PHP, `storage.seeds.from` peut nommer un fichier que le paas.xml rend au build (`files`, render build) : l'entrée PHP le recopie de l'image vers le volume au démarrage, une seule fois |
| Images PHP révisées (v2.81.42) | Catalogue `2026.11.10.php.28` : les quatorze recettes PHP 8.4.27 sur libxslt 1.1.43-r4 (deux failles HIGH publiées le 2026-11-10, qui bloquaient au scan tout build sur une recette full) et Alpine 3.24.4 (zlib 1.4) ; mêmes ids, version de recette +1. Une app passe `build.catalogue` à `2026.11.10.php.28` |
| Explications de refus (v2.81.42) | L'index des refus, que montrent l'API, `paas config plan` et cette référence, dit ce que fait la plateforme pour le relais local (MariaDB en PHP), la copie de stockage et la liste de dépendances d'un `composer.json` |
| Images PHP révisées (v2.81.76) | Catalogue `2026.11.12.php.30` : les quinze recettes PHP 8.4.27 sur Apache httpd 2.4.71-r0 (CVE-2026-119618, CRITICAL sur 2.4.69, publiée le 2026-11-12 : elle refusait au scan tout build d'une app PHP) ; mêmes ids, PHP, extensions et configuration ; une app PHP en service se met à jour en se reconstruisant |
| Vérifications HTTP en PHP, Python et Ruby (v2.81.74, v2.81.75, PR-1635) | `lifecycle.http_checks` (`path`, `expect_status`, `expect_body`) : une page qui répond 200 sans le texte attendu n'est plus servie. Les entrées les jouent à chaque démarrage, après la transition et avant de servir, pendant 60 s ; une release refusée l'est sous `lifecycle_http_check_failed` (Cust), qui nomme la vérification, le statut reçu et le texte attendu |
| Le bord en IPv4 (v2.81.68) | Le bord joint le Service d'une app par sa seule adresse IPv4, comme le routeur TLS. Il alternait entre IPv4 et IPv6 : une app qui ne sert qu'une famille d'adresses, ou répond autrement en IPv6, renvoyait une requête sur deux refusée ou vide (mesuré : Universal Media Server 15.9.0, ses fichiers d'interface) |
| Montées déclarées Java et .NET (v2.81.67) | `build.jvm.dependency_updates` (`groupId:artifactId@version`) et `build.dotnet.dependency_updates` (`Paquet.Id@version`), 64 au plus : la plateforme les lisait depuis v2.77.0, le paas.xml les refusait (clé inconnue). Maven : chaque POM du réacteur (la racine, puis ses modules) gère l'artefact à sa version, et ses dépendances directes qui écrivent leur propre version la prennent, dans le projet et dans chaque profil. Mesuré : Universal Media Server 15.9.0, jackson 2.21.8 et guava 33.7.2-jre, ses 9 failles HIGH levées (build build-b309389b) |
| Un but Maven nommé par son exécution (v2.81.65, v2.81.66) | `build.jvm.goals` accepte `plugin:but@exécution` (`assembly:single@make-jar-with-dependencies` après `prepare-package`) : le build produit le seul jar servi quand la phase `package` assemble aussi une distribution qui exige des fichiers absents ; la liste Maven que produit la plateforme l'accepte aussi (v2.81.66) |
| Frontal Yarn berry d'un build Java ou .NET (v2.81.64) | Le frontal d'un build Java (`build.jvm.frontend`) ou .NET (`build.dotnet.frontend`) peut être en Yarn 2 et suivants, comme celui d'un build Go : la plateforme remplit son miroir sans lancer Yarn, l'étage du frontal installe sans réseau (mesuré : Universal Media Server 15.9.0, react-client en Yarn 4.18.1) |
| Frontal Bun d'un build Go (v2.81.63) | `build.node.package_manager` bun : un frontal que Bun seul verrouille (`bun.lock`) est construit par Bun 1.4.4 sur la recette `go-1.27.3-node24-bun-v12` du catalogue `2026.11.11.go.13` : Bun remplit son cache depuis le verrou, l'étage du frontal installe sans réseau et lance `build_script`, le build Go copie ses `outputs`. Le même catalogue sert l'image git révisée des recettes qui portent git (libexpat 2.10.0). Mesuré : DMARCguard 1.7.3 |
| Projets construits avant la publication (v2.81.61, v2.81.62) | `build.dotnet.prebuild` (recette .NET) : des projets de l'arbre, 8 au plus, construits dans l'ordre (`dotnet build -c Release`, hors réseau) avant la publication, pour une app qui référence les DLL d'une bibliothèque par leur chemin (`HintPath`) ; leurs paquets entrent dans la liste NuGet que produit la plateforme. L'arbre d'un second dépôt se pousse avec l'app : un projet d'un sous-module est refusé, nommé avec son sous-module (v2.81.62), le plan ne lisant que l'arbre poussé. Mesuré : Technitium DNS Server 15.6.2 et sa bibliothèque, DNS servi en TCP et UDP sur l'adresse privée |
| Module autonome (v2.81.60) | `build.node.standalone` (recette pnpm servie) : quand le serveur se suffit (son bundler l'a réuni avec ses dépendances), l'image servie ne porte que l'arbre et les sorties du build, sans installation de production ni magasin ; une dépendance déclarée que le serveur ne charge pas (un compilateur) n'y est plus, ni ses failles. npm et Yarn installent la production et refusent la clé |
| Alertes Falco (v2.81.59) | Une alerte répétée dans les dix minutes compte sur sa ligne (occurrences, dernière vue) au lieu d'en écrire une nouvelle |
| Usage d'une app supprimée (v2.81.58) | L'usage d'une app reste compté jusqu'à sa purge, même quand l'heure est mesurée après elle : la plateforme garde une trace de chaque app purgée (tenant, sous-domaine, dates). La purge d'une app en corbeille n'est plus bloquée une heure par la réadoption de sa base |
| Quota d'un site qui ne limite rien (v2.81.55, v2.81.57) | Sans palier gratuit appliqué (`PAAS_QUOTA_ENFORCER_ENABLED` absent), l'usage est mesuré toutes les 5 minutes, le quota n'est jamais annoncé bloqué (`enforced: false`, pourcentages à 0) et aucune app n'est mise en pause ; la console montre la consommation seule, sans limite ni barre |
| Stockage, apps et addons du quota (v2.81.56, v2.81.57) | Le stockage est ce que les apps occupent à la dernière heure mesurée, plus la somme des Gio·h du mois ; le quota compte les apps non supprimées et leurs addons. Une ligne de consommation à prix nul n'a pas de barre |
| SBOM d'un build (v2.81.54) | Le rappel qui enregistre le SBOM réessaie pendant 90 s une erreur passagère (5xx, connexion refusée ou perdue), comme celui des tests ; un autre refus termine l'étape avec son code HTTP et l'erreur de la plateforme. Un refus isolé faisait échouer le build sans dire pourquoi |
| Maintenance d'une app à processus d'image propre (v2.81.53) | Redémarrage, mise à l'échelle et `paas run` sont admis avec le pod d'un processus à image propre en service : la plateforme reconnaît l'image que la release a admise pour lui. Ils étaient refusés (`admission_runtime_serving_identity_mismatch`) |
| Release d'une app à processus d'image propre (v2.81.52) | La release retrouve les images de ses processus à image propre, admises au push : elle est promue, le compte initial devient lisible (`submit_installation_credentials`) et un retour arrière vers elle restaure ces images. Elle était marquée en échec alors qu'elle servait (`admission_served_observation_mismatch`) |
| Relais local PostgreSQL (v2.81.51) | `services.<nom>.local_endpoint` d'un PostgreSQL, dans les recettes que sert paas-entry (Node, Go, recettes compilées) : l'app se joint en clair à 127.0.0.1 par `{{services.<nom>.local_url}}` (`postgres://…`, sans `sslmode`) ; le relais ouvre TLS vérifié jusqu'au service et retire de l'offre du serveur SCRAM-SHA-256-PLUS, que libpq refuse sur une connexion en clair. Pour un client qui ne fait confiance qu'aux autorités publiques (le pool de Lemmy). En PHP, le client se joint en TLS avec l'autorité du service |
| Identifiants d'avis des exceptions CVE (v2.81.50) | `security.cve_exceptions[].id` et les exceptions de l'opérateur nomment aussi les avis des autres bases que le scan rapporte : `NSWG-ECO-N` (Node.js), `RUSTSEC-AAAA-N`, `GO-AAAA-N`, `PYSEC-AAAA-N`, `TEMP-N-X` (Debian), en plus de CVE et GHSA |
| Processus à image propre à côté d'un cycle de vie (v2.81.47 à v2.81.49, R-0025.2) | Une app qui déclare un cycle de vie peut avoir un processus à image propre (`processes[].build`) : il reçoit les variables, secrets et liaisons de l'app par son environnement et démarre à côté du web ; sa configuration dérivée ne porte pas les services de l'app et garde les sous-modules, fichiers inertes et chemins laissés de côté de son dossier ; un déploiement applique le web d'abord ; `paas config plan` admet, planifie et contrôle l'export de son image sur son dossier. Un processus de l'image du web dans son propre pod reste refusé à côté d'un cycle de vie (Lemmy et lemmy-ui) |
| Révisions d'Ivy en propriétés (v2.81.46) | La résolution d'Ivy lit les propriétés que lui donne le build d'Ant : le `build.properties` du dossier du build, puis `build.jvm.properties`, qui l'emportent ; un `ivy.xml` dont une révision est une propriété (`rev="${x.version}"`) se résout |
| Build Ant avec Ivy (v2.81.45, R-0027.3) | `build.jvm.build_tool` = `ant` : `build.xml` dans le dossier où il tourne, ses cibles dans `goals`, les `-D` dans `properties` ; Ivy 2.5.3 résout `ivy.xml` depuis Maven Central dans la liste produite (`paas/dependencies/maven.lock.json`, avec le jar d'Ivy), le build hors réseau résout depuis elle seule ; un `ivysettings.xml` de l'arbre est refusé (`ENV_JAVA_IVY_SETTINGS_UNSUPPORTED`) (YaCy 1.941) |
| Recette PHP avec brotli (v2.81.44, EX-04.3) | `php-8.4.27-apache-alpine-full-brotli-v15`, l'image full du catalogue 2026.11.10.php.28 et l'extension brotli (`php84-pecl-brotli` 0.21.0), dans le catalogue `2026.11.10.php.29` : une app dont le `composer.json` exige `ext-brotli` la déclare (`build.recipe`), avec la liste exacte de ses extensions (TransLite) |
| Compte initial lu dans un fichier (v2.81.43) | En PHP, le compte initial que crée l'installateur natif (`lifecycle.install`, sans `account.create`) peut recevoir son mot de passe dans un fichier que l'entrée rend avant lui (`lifecycle.start_files`, gabarit avec `{{account.password}}`), comme sur son entrée standard : un installateur en ligne de commande qui lit son compte dans son fichier de configuration (Mautic : `mautic:install` lit `admin_*` dans `config/local.php`) ; jamais en argument |

## 5 octotricies. De v2.82.0 à v2.86.0 (en production depuis le 2026-11-13)

| Fonction | Ce qui change |
|---|---|
| Plage de ports TCP (v2.86.0) | `tcp_ports[].port_range` « A-B » (256 ports au plus, au-dessus de 1023, chacun au même numéro, sans `target_port` ni `route`) s'ouvre en un seul accord de l'opérateur, sur une adresse privée propre à l'app (le pool de l'installation, `PAAS_TCP_PRIVATE_POOL`), qui garde l'adresse du client (relais TURN) ; l'app lit cette adresse dans `{{app.tcp_address}}` (`PAAS_APP_TCP_ADDRESS`). Une entrée sans `port` ni `port_range` est refusée au plan |
| Téléchargements d'un Dockerfile (v2.86.0) | La plateforme lit le Dockerfile sans l'exécuter et télécharge elle-même, hors du pod de build, ce qu'il va chercher : base d'une distribution nommée par étiquette (figée à son empreinte), paquets apt, fichiers HTTPS (`curl`, `wget`, `ADD https://`), épinglés par leur SHA-256 au premier passage ; le build les sert sans Internet. Un téléchargement qu'elle ne sait pas lire est refusé, ligne nommée (`ENV_DOCKERFILE_DOWNLOAD_UNSERVED`) |
| PHP 8.5 (v2.85.0, catalogue `2026.11.13.php.31`) | `php-8.5.12-apache-alpine-v1` (PHP, Apache et les modules de toute la ligne : gd, mbstring, curl, dom, openssl, zip…) et `php-8.5.12-apache-alpine-full-v2` (les extensions de la variante full ; OPcache est intégré à PHP 8.5) |
| Node 26 avec pnpm (v2.85.0, catalogue `2026.11.13.node26.1`) | `engines.node` 26 : la recette `node-26.13.0-pnpm-workspace-v5`, construite et servie par Node 26.13.0 (pnpm 10 à 12) |
| Recette Go avec frontal Yarn et cgo (v2.84.0, catalogue `2026.11.12.go.14`) | `go-1.27.3-node24-yarn-cgo-v13` ; un frontal Yarn classique avec ses espaces de travail se déclare par `build.node.workspaces`, tels que son `package.json` les écrit |
| Go : module du même dépôt et verrous Buf (v2.84.0) | Un `replace` vers un module du même dépôt (`./pkg/…`, avec son `go.mod`) est admis ; les verrous Buf v1 (condensé B4) sont vérifiés auprès du registre ; après les montées déclarées, la ligne de `go.sum` d'un module nouveau est prise à la base de sommes de Go |
| Montées de dépendances (v2.83.0, v2.85.0) | npm : un dépendant monté dans la même liste se lit à sa version déclarée ; pnpm : un paquet partagé passe à la version qu'une montée exige ; Gradle : `build.jvm.dependency_updates`, forcées par un script d'init ; Python : `build.python.dependency_updates` sans liste exacte dans l'arbre ; Yarn classique servi : produites après le push |
| Python : listes de dépendances nommées (v2.85.0) | `build.python.requirements_files` : les fichiers `.txt` d'où un projet aux dépendances dynamiques (`project.dynamic`) tire les siennes, 8 au plus |
| Arbre Node (v2.83.0) | Une dépendance npm `file:` vers un dossier de l'arbre est liée comme un espace de travail ; un `node_modules` que l'arbre versionne comme son code se déclare par `source.vendored_node_modules` ; la recette pnpm servie lit un projet placé sous la racine (`build.node.root`) |
| Sonde qui lit la réponse (v2.82.0) | `healthcheck.expect_body` : un texte que la réponse doit contenir ; la sonde lit le corps (une page d'erreur rendue en 200 n'est plus prête) ; avec `lifecycle.http_checks`, la sonde de démarrage attend leur passage |
| Journal du cycle de vie (v2.82.0) | Chaque commande qui réussit (code, fin de sa sortie) et chaque étape HTTP qui passe sont écrites au journal, secrets masqués ; `failure.json` nomme la dernière étape réussie |
| Composer (v2.82.0) | `ext-Zend-OPcache` est servi par l'OPcache de la recette ; les montées (`build.php.composer_updates`) d'un verrou au content-hash périmé passent, et les extensions des seules dépendances de développement ne les arrêtent plus |
| Publiés le 2026-11-13, après le déploiement | La liste C `c.6` (libvips) et la ligne Go `go.15` (libvips, libtensorflow, ONNX Runtime) ; SSH et borg dans une image servie (`packages.8` : `openssh-server` et la roue `borgbackup==1.4.5` que la plateforme construit) |
| Publiée plus tard | La ligne Meteor (`build.runtime` meteor, `build.meteor`) attend que l'outil de Meteor 3.6 soit révisé (failles CRITICAL de ses dépendances npm) |

## 5 novotricies. v2.87.0 (en production depuis le 2026-11-13)

| Fonction | Ce qui change |
|---|---|
| Aucune application reconnue à son nom (v2.87.0) | La plateforme ne traite jamais une application par son nom : un arbre poussé sans configuration n'est plus reconnu à ses fichiers ni à ses dépendances comme un logiciel connu ; il est lu et planifié comme sa famille (langage, gestionnaire de paquets, verrous), ou refusé par le refus nommé de sa famille. Ce qui est propre à une application se déclare dans son `paas.xml`. |
| Variables d'une image (v2.87.0) | Les variables qu'une image lit pour sa base ne se déduisent plus du nom de l'image : elles se déclarent depuis les champs du service (`services.*.env`, gabarits `{{services.<n>.…}}`) ; le langage de l'instrumentation OpenTelemetry se déclare quand l'image ne le dit pas. |
| Publié le 2026-11-13 : PHP (catalogue `2026.11.13.php.32`) | Les six images PHP 8.4 qui chargent `pgsql` passent à libpq 18.7 (les 38 failles HIGH de libpq 18.6 refusaient leurs builds au scan), les deux images PHP 8.5 à zlib 1.4 ; les recettes gardent leurs identifiants, les plans figés gardent leur catalogue. |

## 5 quadragies. v2.88.0 (en production depuis le 2026-11-14)

| Fonction | Ce qui change |
|---|---|
| Repli d'une application monopage (v2.88.0) | `build.static.fallback` nomme le document que le serveur HTTP de la plateforme rend à un chemin qui ne désigne aucun fichier du site publié (les routes de l'application, un lien profond), au lieu d'une réponse 404. |
| Mises à jour npm à côté des archives Git (v2.88.0) | `build.node.dependency_updates` s'applique quand le verrou tient des archives Git que le build fournit (`build.node.git_archives`) ; ces archives restent à leur commit. |
| Mises à jour Composer et vendor livré (v2.88.0) | `build.php.composer_updates` s'applique à côté de `build.php.composer_rebuild_committed_vendor` : le dossier `vendor` livré est reconstruit depuis le verrou révisé. |
| Verrous Yarn incomplets (v2.88.0) | Une dépendance qu'aucune entrée du `yarn.lock` ne verrouille (les variantes d'un autre système) est réparée une fois par la plateforme au lieu d'être refusée ; le verrou de l'arbre reste tel quel. |
| Python (v2.88.0) | Un paquet qu'un `uv.lock` ou un `poetry.lock` prend à l'index PyTorch des builds pour processeur est acquis par l'empreinte que le verrou épingle ; une mise à jour de `build.python.dependency_updates` remplace l'épinglage exact de son paquet dans les listes de l'app. |
| Données de dépendances publiées (v2.88.0, N1.DATA) | Les correctifs de verrou (npm, Composer), de manifestes et de dépendances JVM, et les instantanés du registre npm, sont des documents publiés au magasin des catalogues, que le `paas.xml` désigne par leur empreinte : un correctif nouveau se publie sans nouvelle version de la plateforme. Un instantané vaut pour le verrou dont il est tiré : la préparation le reconstruit depuis le registre officiel et ne l'admet qu'à son empreinte (`ENV_NPM_REGISTRY_SNAPSHOT_SCOPE` au plan pour un instantané tiré d'un autre verrou). |
| Erreurs nommées (v2.88.0) | Une extension PostgreSQL que la base refuse de créer est nommée, avec la clé `services.<nom>.extensions` qui la déclare ; un Prisma qui ne trouve pas OpenSSL 3 dans les images de la plateforme (avant 4.13.0) est refusé au plan, la voie de sortie nommée ; une résolution Maven au-delà de son budget dit la phase où elle s'est arrêtée ; une préparation des tests en échec propose `<test><tree>built</tree></test>`. |

## 5 unquadragies. v2.89.0 (en production depuis le 2026-11-14)

| Fonction | Ce qui change |
|---|---|
| PHP 8.5 servi par Apache (v2.89.0) | La configuration Apache que la plateforme rend charge le module de la ligne PHP de la recette (`mod_php85.so` pour 8.5) ; le build la lit avec Apache (`httpd -t`) et échoue, en la nommant, si la recette ne peut pas la servir, au lieu de chaque démarrage. |
| Montées Composer d'un projet en sous-dossier (v2.89.0) | Avec `build.php.composer_project`, les montées déclarées (`build.php.composer_updates`) sont produites et installées pour le verrou du projet (`paas/dependencies/<projet>/composer.lock`), au lieu d'être ignorées. |
| Montées Composer et dépôts déclarés (v2.89.0) | Une montée se fait à côté d'un dépôt `package` écrit dans le `composer.json` (ses paquets restent tels que le verrou les tient) ; un dépôt encore refusé est nommé, par son adresse ou ses paquets. Un paquet que le verrou installe depuis sa source Git seule s'acquiert par l'archive de son commit sur sa forge (GitHub, Codeberg, gitlab.com, framagit.org). |
| Roues Python épinglées par leur adresse (v2.89.0) | `build.python.wheel_origins` déclare les origines https (un préfixe exact qui finit par `/`, par exemple les publications d'un dépôt GitHub) d'où un `uv.lock` épingle des roues par leur adresse avec leur empreinte : la plateforme les acquiert hors du build, vérifiées par cette empreinte, et ne suit les redirections de GitHub que vers les hôtes de ses fichiers ; une adresse hors de ces origines est refusée, nommée. |

## 5 duoquadragies. v2.90.0 (en production depuis le 2026-11-14)

| Fonction | Ce qui change |
|---|---|
| Montées Python à côté de l'index de PyTorch (v2.90.0) | Les montées déclarées (`build.python.dependency_updates`) révisent un `uv.lock` ou un `poetry.lock` qui prend un paquet sur un index que sert la plateforme (`torch` `+cpu`, l'index de PyTorch) : la résolution reste complète, ce paquet garde sa version et l'empreinte du verrou, et le profil `pytorch-cpu` admet la liste révisée ; une montée de ce paquet-là se change dans la liste de l'app (`ENV_PYTHON_DEPENDENCY_UPDATE_INDEX`). |
| Montées Python écrites comme l'index (v2.90.0) | Une montée s'écrit comme le registre écrit la version : `nom@X.Y`, `nom@X.Y.Z` ou `nom@X.Y.Z.postN` ; une pré-version, une version de développement ou locale et une plage sont refusées, le refus nommant les formes admises. |
| Verrou Yarn d'un projet à espaces de travail (v2.90.0) | La plateforme produit le verrou d'un projet Yarn classique à espaces de travail (`build.node.workspaces`) : les manifestes des membres sont lus avec celui du projet, une entrée hors de sa plage depuis un membre se répare comme une autre, et la liste produite est périmée dès qu'un manifeste de membre change. |
| Meteor (v2.90.0) | Le serveur du bundle s'installe sans réseau ; un arbre Meteor garde le Dockerfile qu'il déclare (`build.source_dockerfile`) ; ses services déclarés, MongoDB compris, sont réservés et liés. |
| Recettes publiées après les producteurs (v2.90.0) | Les producteurs admettent une recette par sa chaîne d'outils (famille, capacité, gestionnaire de paquets), non par une liste d'identifiants : une recette publiée après eux (Node 26 avec npm) n'est plus refusée à la préparation. |

## 5 tresquadragies. v2.91.0 (en production depuis le 2026-11-14)

| Fonction | Ce qui change |
|---|---|
| Yarn classique : dépendance Git du verrou (v2.91.0) | Une entrée du verrou résolue par un dépôt Git (`git+https://…#<commit>`) s'installe hors réseau depuis l'archive que le `paas.xml` déclare (`build.node.git_archives` : l'adresse `resolved` du verrou et le sha256 de l'archive), en Yarn classique et pour le frontend Yarn d'un build Go ; un `integrity` qui porte deux empreintes est admis quand l'une d'elles est celle de l'archive. |
| Yarn classique : `engines` des dépendances (v2.91.0) | `build.node.ignore_engines` (booléen) installe sans le contrôle `engines.node` des dépendances (`--ignore-engines`), au build, dans l'image servie, aux tests et quand la plateforme produit le verrou ; Yarn classique et frontend Yarn d'un build Go. Un frontend que Yarn berry construit refuse les clés de Yarn classique (`ENV_YARN_BERRY_KEY_UNSUPPORTED`). |
| Go avec un frontend Node : paquets écrits par le frontend (v2.91.0) | Un paquet du module Go que le frontend Node écrit sous ses sorties (`build.node.outputs`, par exemple un paquet qui embarque les fichiers construits) n'est plus refusé à la préparation (`ENV_GO_PACKAGE_UNRESOLVED`) : il est vendu sans lui et le frontend l'écrit au build. |
| Composer : montées et vendor reconstruit (v2.91.0) | Une montée déclarée (`build.php.composer_updates`) révise le verrou et ne s'installe qu'en `composer-install-lock-v1` ; un autre mode est refusé au plan (`ENV_COMPOSER_DEPENDENCY_UPDATE_MODE`). Un vendor commité reconstruit admet un paquet sans commit, identifié par son archive https et son empreinte. |
| Go : bibliothèques signées et pkg-config (v2.91.0) | Les bibliothèques déclarées (`build.go.libraries`) s'installent hors réseau sur la base de la chaîne, avec `pkg-config` (catalogue `go.16`, miroir `c-libraries-wolfi-v5`) ; une fermeture qui ne s'installe pas arrête le build par `ENV_GO_LIBRARY_INSTALL`, nommé, au lieu d'une erreur d'apk. |

## 5 quaterquadragies. v2.91.1 (en production depuis le 2026-11-15)

| Fonction | Ce qui change |
|---|---|
| Dockerfile : script de démarrage posé par un COPY (v2.91.1) | Un script de démarrage (`ENTRYPOINT`, `CMD`) lancé par son chemin, qu'un `COPY` du même étage pose depuis le contexte, est lu dans le contexte et jugé par la règle de démarrage (rien n'y récupère, ne clone ni ne génère l'application) ; un script ou une instruction que la lecture ne relie à rien est refusé en nommant l'instruction, le programme et la ligne. |
| Maven : dépôts muets écartés (v2.91.1) | La production de la liste des dépendances sonde les dépôts que nomment les POM (8 s, 16 au plus) ; un dépôt qui ne répond pas est bloqué pour toute la résolution et retiré de la liste ; git-commit-id est sauté (`maven.gitcommitid.skip`). Une production hors budget nomme ces dépôts et les modules qui restaient à construire. |
| Services : révision services.4 et extension bloom (v2.91.1) | La révision `2026.11.14.services.4` révise huit images (0 HIGH, 0 CRITICAL) ; l'extension PostgreSQL `bloom` est servie sur PostgreSQL 16 et 17, avec et sans PostGIS. |
| Yarn classique avec OpenSSL 3 (v2.91.1) | `build.node.runtime_libraries` = `openssl3` avec la recette `node-24.20.0-yarn-classic-v2` (ligne `node-yarn-24-libraries`, catalogue `2026.11.15.node-yarn-libraries.1`) : l'image servie est Node 24.20.0 sur Wolfi, avec OpenSSL 3 et zlib ; la recette v1 avec `openssl3` est refusée en nommant la v2. |
| Prisma de 3.13 à 4.12 avec OpenSSL 3 (v2.91.1) | Sur cette recette, la plateforme nomme à Prisma ses moteurs `debian-openssl-3.0.x` (le commit que le verrou épingle), au build, aux tests et dans l'image servie ; `@prisma/engines` se déclare dans `build.node.install_scripts` et les douze adresses de ses moteurs dans `assets` ; une adresse manquante est refusée par son nom (`ENV_NODE_PRISMA_ENGINES_UNDECLARED`). |
| Mises à jour de sécurité des paquets système (v2.91.1) | Quand une liste `runtime-packages` plus récente publie, pour un paquet de `runtime.packages`, une version qui corrige une faille HIGH ou CRITICAL du scan de l'image servie, l'alerte des mises à jour de sécurité le dit ; en mode automatique, la plateforme inscrit la mise à jour dans `paas/security-updates.json`, construit ce commit et le sert. Un paquet déclaré avec sa version est seulement alerté. |

## 5 quinquadragies. v2.91.2 (en production depuis le 2026-11-15)

| Fonction | Ce qui change |
|---|---|
| Prisma : le client à son emplacement par défaut, en Yarn classique (v2.91.2) | Avec les moteurs que la plateforme nomme à Prisma, le client que `prisma generate` écrit à son emplacement par défaut (`node_modules/.prisma`) passe dans l'image servie, dont l'installation de production reconstruit `node_modules` ; un client généré ailleurs se déclare comme sortie (`build.node.outputs`). |
| Prisma : les moteurs en npm, pnpm et Yarn classique (v2.91.2) | La plateforme écrit, depuis leurs gzips déclarés dans `assets`, les moteurs que le script de `@prisma/engines` de la version verrouillée télécharge (de 3.13 à 7.x), puis les nomme à Prisma au build, aux tests et dans l'image servie ; `@prisma/engines` n'a plus à être dans `build.node.install_scripts`. À partir de 7.0, le moteur de schéma statique (`linux-static-x64`). Une adresse absente est refusée par son nom (`ENV_NODE_PRISMA_ENGINES_UNDECLARED`). |
| Réanalyse quotidienne de l'image servie (v2.91.2) | Chaque jour (03:30 UTC), la plateforme réanalyse le SBOM du build que sert chaque app avec la base de failles du jour, sans retirer l'image ; l'alerte des mises à jour de sécurité lit cette réanalyse avant le scan du build, et `paas apps info` la montre (« Served image rescan »). |
| Capacités Linux non accordées : refus nommé (v2.91.2) | Un build dont le paas.xml ajoute des capacités (`runtime.security.capabilities_add`) que l'opérateur n'a pas accordées à l'app est refusé dès son lancement en les nommant (`PLAN_CAPABILITY_NOT_GRANTED`, au client : les demander à l'opérateur, une par une avec sa raison, ou les retirer) ; jusque-là, une indisponibilité présumée de la plateforme. |
| Go : des montées de modules qui se contredisent (v2.91.2) | Un `go get` refusé des montées déclarées (`build.go.module_updates`) donne la raison de Go : une liste qui se contredit (une version déclarée en requiert une plus haute d'un autre module de la liste) est refusée avec la version à déclarer (`ENV_GO_MODULE_UPDATE_CONFLICT`), un module ou une version que le proxy de modules ne sert pas aussi (`ENV_GO_MODULE_UPDATE_UNKNOWN`). Déclarer d'abord les modules du haut du graphe : la sélection minimale monte leurs dépendances. |

## 5 sexquadragies. v2.91.3 (en production depuis le 2026-11-15)

| Fonction | Ce qui change |
|---|---|
| Yarn classique : une montée vise sa ligne (v2.91.3) | `build.node.dependency_updates` monte la ligne majeure de la version déclarée (la majeure, `0.y` d'une version 0.y.z) : une instance d'une autre ligne que sa plage refuse garde sa ligne, résolue de nouveau dans sa plage (postcss 8 monté à côté du postcss 6 d'un greffon plus ancien) ; une instance de la même ligne qui la refuse reste refusée, nommée. |
| Yarn classique : les dépendances de développement chargées au lancement (v2.91.3) | `build.node.runtime_dependencies`, comme en npm et pnpm : le CLI que lance le cycle de vie (`prisma migrate deploy`) passe dans l'image servie avec ce qu'il requiert, copié de l'installation complète hors ligne là où l'installation de production laisse son chemin libre ; une autre version au même chemin est refusée, nommée. |
| esbuild avant 0.13 : son binaire écrit par la plateforme (v2.91.3) | esbuild avant 0.13 (vite 2.0 à 2.5) n'a son binaire que par son script d'installation : la plateforme l'écrit au build et aux tests depuis l'archive de `esbuild-linux-64` de la même version, déclarée dans `assets` (`https://registry.npmjs.org/esbuild-linux-64/-/esbuild-linux-64-<version>.tgz`, sa SHA-256) ; sans elle, le plan nomme l'adresse (`ENV_NODE_ESBUILD_BINARY_UNDECLARED`). |
| Build Node : des échecs nommés (v2.91.3) | Un sous-chemin qu'un paquet installé n'exporte pas (`ERR_PACKAGE_PATH_NOT_EXPORTED`, une correspondance de dossier que Node ne lit plus depuis 17) est refusé par son nom, au client (`ENV_NODE_PACKAGE_SUBPATH_NOT_EXPORTED`) ; la ligne d'erreur citée est celle du programme, plus la ligne de fin de Yarn ou de npm ; une adresse que le miroir du build refuse pendant un script déclaré nomme la copie du paquet qui l'a demandée ; un échec sans sortie de commande n'est plus imputé à un code recopié d'une autre étape. |

## 5 septquadragies. v2.92.0 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| PHP : retirer du vendor ce que l'app n'exécute pas (v2.92.0) | `build.php.composer_vendor_exclude` (avec `composer-install-lock-v1`) : jusqu'à 32 chemins du vendor que l'installation Composer écrit (`vendor/…`, ni `autoload.php` ni `composer/`, aucun dans un autre), retirés de l'image servie après l'installation et sa vérification ; un chemin absent après l'installation est refusé (`ENV_COMPOSER_VENDOR_EXCLUDE_MISSING`), un chemin hors du vendor aussi (`ENV_COMPOSER_VENDOR_EXCLUDE_INVALID`) ; l'image garde la liste retirée avec l'empreinte de chaque fichier (`/opt/paas-dependencies/composer.excluded.json`). Pour des binaires précompilés qu'un paquet livre pour d'autres usages, que le scan lit. |
| Scan : les binaires précompilés de l'app ou de ses dépendances (v2.92.0) | La bibliothèque standard de Go d'un exécutable que l'arbre ou le vendor apporte tout construit est au client, pas à la plateforme ; le refus du scan nomme ces binaires (`details.prebuilt_binaries` : chemin, version de Go, CRITICAL et HIGH). Remèdes : monter la dépendance qui le livre, l'accepter par `cve_exceptions`, ou le retirer de l'image servie. |
| Node 22 et plus : `require(esm)` nommé (v2.92.0) | Un fichier chargé par `require` qui a une syntaxe de module est chargé comme un module ES, où `module`, `exports`, `require`, `__dirname` et `__filename` n'existent pas : le build est refusé par son nom, au client (`ENV_NODE_REQUIRE_ESM_LOADED`, avec le fichier) ; la voie : `NODE_OPTIONS` à `--no-experimental-require-module` dans `build.env`, ou monter le paquet. |
| Build Node : chaque sortie déclarée vérifiée là où elle est copiée (v2.92.0) | Chaque chemin de `build.node.outputs` est vérifié par l'étape même qui le copie, que BuildKit ne peut devancer en calculant les empreintes de ses copies : une sortie que le build ne produit pas est refusée par son nom, au client (`ENV_NODE_BUILD_OUTPUTS_EMPTY`). |
| Télémétrie : les variables posées par `paas config set` restent celles de l'app (v2.92.0) | Une variable `OTEL_*` posée dans la configuration de l'app (`paas config set`) n'est plus écrasée par celles de la plateforme, qui ne pose que les variables de télémétrie que l'app ne déclare pas. Une variable `OTEL_*` déclarée dans l'`env` du `paas.xml` est encore écrasée (correction prévue dans la version suivante). |

## 5 octoquadragies. v2.92.1 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| Télémétrie : l'`env` du paas.xml aussi (v2.92.1) | Une variable `OTEL_*` que l'`env` du paas.xml déclare reste celle de l'app, comme celle de sa configuration (`paas config set`) depuis v2.92.0 : la plateforme n'y écrit plus ses propres valeurs. |
| Télémétrie : le protocole du point d'arrivée injecté (v2.92.1) | Avec son point d'arrivée OTLP/HTTP (le collecteur, port 4318), la plateforme pose `OTEL_EXPORTER_OTLP_PROTOCOL` = `http/protobuf` : un SDK dont l'exportateur par défaut est gRPC exporte par HTTP. Une app qui déclare son propre point d'arrivée ne reçoit ni l'un ni l'autre (son protocole est le sien) ; un protocole qu'elle déclare reste le sien. |
| Build refusé : le résumé commence par le refus (v2.92.1) | Quand un refus documenté arrête une commande du build de l'image, le résumé de l'erreur commence par son code et son détail, puis l'étape et le code de sortie : « Le build s'est arrêté sur CODE : détail (étape [vertex] du build de l'image, code de sortie N) », ce que `paas builds list` montre ; jusque-là, il citait d'abord la commande. |
| Refus : le détail lu sur la ligne qui le lève (v2.92.1) | Le détail d'un refus (`details.refusal.detail`) est lu sur la ligne qui le lève, jamais dans le source d'un programme que Node répète avant elle (un contrôle `node -e` de la plateforme). |
| Réanalyse de l'image servie : l'image telle qu'elle est servie (v2.92.1) | La réanalyse quotidienne lit l'image telle qu'elle est servie, et non toutes les couches de son build : une version qu'une couche supérieure recouvre (une base apk réécrite par chaque couche qui installe) ne compte plus, et une image propre n'y montre plus de faille. Un SBOM dont l'ordre des couches manque est réanalysé avec sa cause. |

## 5 novoquadragies. v2.93.0 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| `build.node.dependency_overrides` (v2.93.0) | Des versions forcées (nom@X.Y.Z, 64 au plus) au-delà des plages qui les refusent (épinglage exact, ligne fermée) : chaque instance du paquet à cette version, le plan nomme chaque plage quittée, la copie de build porte la décision dans son package.json (npm : overrides, Yarn classique : resolutions), l'arbre reste intact ; npm servi ou frontend npm, Yarn classique servi ; refusée par son nom ailleurs. |
| `build.node.dependency_updates` et `build.node.dependency_overrides` sur un arbre npm sans package-lock.json (v2.93.0) | npm écrit, depuis package.json, le verrou que la plateforme produit ; chaque instance y atteint la version déclarée, sinon la plage qui l'en empêche est nommée. |
| npm, corrigé (v2.93.0) | Une montée déclarée à côté d'une archive Git que le build fournit (`build.node.git_archives`) n'est plus refusée à la production : la dépendance prise sur Git que le verrou épingle reste à son commit, comme le plan l'admet. |
| Yarn classique, corrigé (v2.93.0) | Une montée déclarée avec celle du paquet qui la demande est lue à la version montée de ce paquet, comme en npm depuis 2.83.0 ; elle était refusée par la plage de la version d'avant. |
| .NET, corrigé (v2.93.0) | Le plantage connu au démarrage d'une étape (« Internal CLR error. (0x80131506) ») est relancé, trois essais au plus, quel que soit son code de sortie ; seul le code 139 l'était. |
| Erreurs, corrigé (v2.93.0) | Le remède d'un scan bloqué propose une montée par paquet Node, sur sa ligne installée, et la version forcée (`build.node.dependency_overrides`) quand la correction n'existe que sur une autre ligne. |
| Build pnpm, corrigé (v2.93.0) | Le plan voyage compressé dans la PipelineRun, et un plan qu'une PipelineRun ne peut pas porter est refusé par sa taille (`ENV_PLAN_LIMIT`) ; un gros espace de travail laissait une PipelineRun qui ne finissait jamais. |

## 5 quinquagies. v2.93.1 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| Versions forcées (npm), corrigé (v2.93.1) | La référence $nom qu'une app écrit à toute profondeur de ses overrides (sous un autre paquet) est admise à côté de la version forcée de ce paquet, comme npm la lit ; seule celle du premier niveau l'était. |
| Listes produites (npm), corrigé (v2.93.1) | Une liste qui garde à son commit une dépendance prise sur Git (`build.node.git_archives`), sous des montées ou des versions forcées, est acceptée à sa livraison ; elle était refusée (`ENV_NPM_GIT_ARCHIVE_NOT_DECLARED`). |
| Montées et versions forcées (npm), corrigé (v2.93.1) | Une instance que l'archive d'un autre paquet groupe (inBundle) est refusée au plan par son nom, avec ce paquet ; monter ou forcer ce paquet apporte ce que groupe sa nouvelle version, comme npm l'écrit. Le plan admettait la montée, que la production refusait. |
| Versions forcées (Yarn classique), corrigé (v2.93.1) | Une dépendance directe forcée prend aussi la version pour spécification ; Yarn 1 ne lui applique pas la résolution, et son verrou ne s'installait pas figé. |
| Paquets système, corrigé (v2.93.1) | La liste runtime-packages (packages.10) publie sqlite-libs, la bibliothèque partagée libsqlite3.so.0 que chargent les apps .NET ; le paquet sqlite n'apporte que le programme sqlite3. |
| Refus et remède, corrigé (v2.93.1) | Une montée refusée par une plage nomme la version forcée (`build.node.dependency_overrides`) comme issue, en npm et en Yarn classique ; le remède d'un scan bloqué dit quoi faire de ce refus et d'une instance groupée. |

## 5 unquinquagies. v2.93.2 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| Versions forcées (npm), corrigé (v2.93.2) | Sous des versions forcées, le contrôle des dépendances de pairs lit le package.json que porte la copie de build, comme npm ci : une référence $nom de l'app suit la version forcée de nom ; il lisait celui de l'arbre et refusait le pair que le verrou produit place. |
| Refus d'une production de liste, corrigé (v2.93.2) | La règle et le chemin de `ENV_DEPENDENCY_RESOLUTION_FAILED` et de `ENV_DEPENDENCY_RESOLUTION_UNSUPPORTED` valent pour tous les gestionnaires (npm, Yarn, pnpm, Bun, Bundler, Composer, Maven, NuGet), pas pour pip seul. |
| Mises à jour et versions forcées (npm), corrigé (v2.93.2) | La liste produite porte les dépendances optionnelles d'une version montée ou forcée et de ce qu'elle ajoute (les binaires de chaque plateforme), optionnelles, comme npm les écrit ; npm ci refusait la liste sans elles (Missing: … from lock file). La plateforme les contrôle avant le build. |

## 5 duoquinquagies. v2.93.3 (en production depuis le 2026-11-16)

| Fonction | Ce qui change |
|---|---|
| Yarn classique servi, à parité avec npm (servi comme lui, `build.node.projects` depuis 2.50.0), corrigé (v2.93.3) | Les autres projets Yarn classique de l'arbre que le build installe (un client web et son yarn.lock), chacun installé hors ligne depuis son verrou, construit par une étape dans son dossier, jamais servi : ce qu'il construit rejoint l'image par outputs, son node_modules jamais. La projection refusait la clé pour une app servie par Yarn. |
| Liste npm produite, corrigé (v2.93.3) | Une dépendance optionnelle qu'une liste écrite avant 2.93.2 n'a pas, ou tient hors de sa plage, se refuse en disant de produire la liste à nouveau (paas dependencies produce), et non de déclarer sa mise à jour. |

## 5 tresquinquagies. v2.94.0 (en production depuis le 2026-11-17)

| Fonction | Ce qui change |
|---|---|
| `web.front` en recette Python et Ruby (v2.94.0) | paas-entry sert le frontal à côté de l'entrée de la recette, qui lance toujours ses processus ; une route mène au processus web ou à un dossier de l'image ou d'un volume (root), comme le nginx amont d'une app Django sert /static/ et /images/. Un processus qui déclare une attente d'arrêt de plus de 25 secondes est refusé avec le frontal. |
| `services.<nom>.trust` = system (v2.94.0) | L'autorité d'un service que la plateforme décrit rejoint la confiance système de chaque conteneur de l'app qui reçoit ses variables, un processus dans son propre pod compris (fichier sous /etc/paas/services-ca, nommé par SSL_CERT_DIR avant les dossiers du système), pour un programme Go qui joint le service lui-même. |
| Entrées Python et Ruby, corrigé (v2.94.0) | Un contrôle `lifecycle.checks` ou `lifecycle.file_checks` en échec s'écrit avec sa clé, sa requête, la valeur obtenue et l'attendue (un fichier : son état et le texte déclaré), sans aucune valeur secrète, comme dans l'entrée PHP : l'échec est imputé au fichier du client, et non plus présumé de la plateforme. |
| Correctif (v2.94.0) | Hors PHP, `web.aliases` et `web.static_paths` sont refusées à leur propre clé, par un message qui nomme la voie d'un dossier servi (`web.front.routes`[].root), et non plus avec tout le bloc web. |
| Réanalyse quotidienne des images servies, corrigé (v2.94.0) | Un build remplacé pendant le relevé est compté à part (« plus servi ») et le relevé finit sans échec ; un autre refus le fait toujours échouer. |
| Console, corrigé (v2.94.0) | Le badge Cust / Paas d'une app et son filtre suivent la lecture du jour d'un échec reclassé, l'infobulle dit le verdict enregistré. |

## 5 quaterquinquagies. v2.95.0 (en production depuis le 2026-11-17)

| Fonction | Ce qui change |
|---|---|
| pnpm (v2.95.0) | Le réglage supportedArchitectures de pnpm-workspace.yaml est admis. La préparation acquiert aussi, depuis le verrou et avec leur SHA-512, les paquets des plateformes déclarées (current = linux, x64, glibc), champ par champ comme pnpm les installe ; son reçu les nomme (architectures). Un autre champ, un mot ou une liste vide restent refusés. |
| Build par Dockerfile avec des téléchargements déclarés, corrigé (v2.95.0) | Le dossier des preuves que crée la préparation est ouvert à l'étape de build (et collant) ; jusqu'ici le build s'arrêtait avant de commencer (Permission denied). |
| Go, corrigé (v2.95.0) | Après `build.go.module_updates`, la complétion du go.sum lit aussi l'arbre vendor (tous les tags de build) et exécute la commande que Go nomme, à la version sélectionnée ; un paquet importé par un fichier d'une autre plateforme n'est plus refusé faute de ligne (`ENV_GO_MODULE_CHECKSUM_MISMATCH`). |
| Installateur, corrigé (v2.95.0) | Le correctif du Redis d'Argo CD épingle l'image de la version installée (8.10.1), et le plan nomme les champs qu'un autre gestionnaire possède et montre ce que l'écriture forcée changerait. |

## 5 quinquinquagies. v2.96.0 (en production depuis le 2026-11-17)

| Fonction | Ce qui change |
|---|---|
| Go (v2.96.0) | `build.go.experiments` pose les expériences du compilateur Go du build (GOEXPERIMENT, pour go build et les tests de l'étape) : une liste fermée, nojsonv2 d'abord (Go 1.27 implémente encoding/json sur json/v2 par défaut), chaque nom une fois ; un autre nom est refusé avec la liste (`ENV_GO_EXPERIMENT_INVALID`). |
| Go (v2.96.0) | `build.go.archives` fait l'archive zip d'un dossier que le build a produit (la sortie du frontal), à un chemin .zip de l'arbre, après les étapes et avant go build, pour un programme qui l'embarque : entrées nommées depuis la racine de l'arbre, dates et modes fixés, déterministe ; son SHA-256 au journal du build. |
| Node 26 (v2.96.0) | La révision node26.2 de la ligne pnpm (recette node-26.13.1-pnpm-workspace-v5) sert Node 26.13.1 (CVE-2026-123863 de 26.13.0, HIGH) ; elle est nommée en correction d'un build de node26.1 refusé au scan pour son Node. |
| Build par Dockerfile avec des téléchargements déclarés, corrigé (v2.96.0) | La clé du miroir local est lisible par l'étape de build ; jusqu'ici le build s'arrêtait sur MIRROR_KEY_INVALID. |
| Un build sans réseau dont Turbopack (next/font/google) n'a pas pu joindre un hôte nomme cet hôte, corrigé (v2.96.0) | `ENV_ASSET_HOST_UNDECLARED` dans une recette qui sert les ressources déclarées (assets), au lieu d'une cause présumée de la plateforme. |

## 5 sexquinquagies. v2.97.0 (en production depuis le 2026-11-17)

| Fonction | Ce qui change |
|---|---|
| PHP (v2.97.0) | `build.php.composer_overrides` force la version d'un paquet du composer.lock au-delà de l'exigence du composer.json racine qui le retient (vendeur/nom@X.Y.Z ; une exigence de require ou require-dev) : la plateforme révise le verrou de l'arbre sous cette exigence, la copie de build la porte, l'arbre est inchangé et le reçu la nomme (forced) ; en composer-install-lock-v1. |
| Go (v2.97.0) | `build.go.module_updates` admet une pseudo-version canonique (vX.0.0-AAAAMMJJhhmmss-abcdef123456 et ses deux autres formes), plus récente que l'exigence du go.mod dans l'ordre des versions de Go : un module sans version étiquetée se monte. |
| Un push dont le webhook Forgejo dépasse 8 Mio (un historique importé) démarre son build, corrigé (v2.97.0) | La route lit jusqu'à 64 Mio ; au-delà, le refus est nommé, au journal du plan de contrôle et dans la réponse que Forgejo garde. |
| pnpm, corrigé (v2.97.0) | La révision du verrou (`build.node.dependency_updates`) d'un espace de travail qui corrige des paquets (patchedDependencies) reçoit les correctifs du dossier patches/ ; un correctif cité absent de l'arbre est nommé (`ENV_PNPM_PATCH_MISSING`). |
| Yarn classique, corrigé (v2.97.0) | La grammaire du verrou lit le champ name que Yarn 1 écrit sous une entrée en alias (<alias>@npm:<paquet>@<plage>) ; un tel verrou était refusé à cette ligne (`ENV_YARN_LOCK_SYNTAX`). |

## 5 septquinquagies. v2.98.0 (en production depuis le 2026-11-18)

| Fonction | Ce qui change |
|---|---|
| Go (v2.98.0) | `build.go.local_modules` prend un module requis dans un dossier de l'arbre du module (relatif à `build.go.module_root`, 8 au plus) : la plateforme le remplace par ce dossier dans la copie de build (replace, comme un go.work), l'arbre inchangé. |
| pnpm (v2.98.0) | `build.node.projects` installe les autres projets pnpm de l'arbre, chacun depuis son propre verrou, hors ligne et avant le build, dépendances de développement comprises, comme npm et Yarn. |
| Paquets système (v2.98.0) | Un processus Python peut lancer par son nom le programme d'un paquet déclaré dans `runtime.packages` (sshd d'openssh-server). |
| CLI (v2.98.0) | `paas db credentials` lit l'addon de base de données de l'app (`--addon` quand elle en a plusieurs) et `paas addons:credentials` l'identifiant que `paas addons` affiche ; `--output` écrit les identifiants dans un fichier en 0600. |
| Yarn classique, corrigé (v2.98.0) | Une entrée résolue en archive codeload de GitHub, sans integrity, se déclare dans `build.node.git_archives` (son resolved, le SHA-256 de l'archive) et se pose dans le miroir comme Yarn la lit ; elle était refusée comme entrée incomplète. |
| Correctif (v2.98.0) | `runtime.python_packages` était refusé par la projection de chaque recette (une clé non exécutée) ; l'étape de finition met aussi /usr/sbin et /sbin sur le chemin quand elle installe des paquets système. |

## 5 octoquinquagies. v2.99.0 (en production depuis le 2026-11-18)

| Fonction | Ce qui change |
|---|---|
| Une base PostgreSQL réservée gagne les extensions publiées que son application ajoute (`services.<nom>.extensions`) (v2.99.0) | La plateforme les crée dans la base, à leur version publiée, et l'app attend qu'elles le soient ; une extension non créée est nommée. Une version antérieure de l'app qui en demande moins garde la base telle quelle. La première extension d'une base qui n'en a aucune change de profil : refusée, chaque clé qui change nommée. |
| pnpm, corrigé (v2.99.0) | `build.node.dependency_updates` monte la ligne de la version déclarée (sa majeure), une montée par ligne ; la production ne résout plus que les instances remplacées (pnpm update résolvait de nouveau les dépendances des pairs installés : Babel, bson, une préversion). Le remède d'un scan bloqué propose une montée par ligne pour pnpm, jamais une préversion. |
| pnpm, corrigé (v2.99.0) | Un autre projet de `build.node.projects` sans `pnpm-workspace.yaml` à lui est installé depuis son propre verrou (`--ignore-workspace`) ; pnpm l'installait avec l'espace de travail au-dessus de lui, et souvent n'installait rien, sans erreur. Sous un espace de travail de l'arbre, pnpm 12.3.4, qui lit encore le verrou de cet espace, est refusé, nommé. |
| pnpm, corrigé (v2.99.0) | Une étape pnpm dans le dossier d'un autre projet tourne sans le contrôle des dépendances, que pnpm 11 refusait quand l'espace de travail racine écrit `pnpmfile: []`. |
| Un programme que l'entrée ne peut pas lancer est nommé avec sa cause, corrigé (v2.99.0) | Absent de l'image (introuvable dans le PATH), interpréteur de sa première ligne absent, exécution refusée ou non exécutable ; jusqu'ici, l'erreur du système seule. |
| Référence du paas.xml, corrigé (v2.99.0) | `runtime.python_packages` a sa ligne mesurée (utilisable avec python3 dans `runtime.packages`, refusée par les deux recettes Python de la matrice) ; le fichier des statuts est de nouveau généré. |
| Portée de la production pnpm (v2.99.0) | Mesurée sous pnpm 10.34.6 : seules les instances remplacées bougent. Sous pnpm 11 et 12, la production peut encore toucher d'autres paquets ; le contrôle refuse alors la liste, en nommant chaque paquet (PR-1862). |

## 5 novoquinquagies. v2.99.1 (en production depuis le 2026-11-18)

| Fonction | Ce qui change |
|---|---|
| npm, corrigé (v2.99.1) | `build.node.dependency_updates` monte la ligne de la version déclarée (sa majeure, 0.y ou 0.0.z), une montée par ligne, comme pnpm et Yarn classique, avec le verrou de l'arbre comme sans lui ; une instance d'une autre ligne n'est plus montée. Le remède d'un scan bloqué propose encore une montée par paquet en npm. |
| pnpm, corrigé (v2.99.1) | Les correctifs que cite `patchedDependencies`, sources de la liste produite, sont admis par le contrôle de `paas/dependencies.json` avec les signes que pnpm met dans leur nom (@ d'un scope et d'une version, + d'un build, ~) ; la liste était refusée à sa livraison. Chaque condition d'une source refusée est nommée par ses mots. |
| Releases, corrigé (v2.99.1) | Une release dont l'image tourne sous le dépôt d'une autre app au même condensé (une app recréée avec la même image) est servie, avec ses répliques, quand le gabarit appliqué nomme son image ; elle se disait indisponible, 0 réplique. |
| Identifiants initiaux, corrigé (v2.99.1) | Le refus 409 nomme sa cause par un code : `N3_CREDENTIALS_NOT_PROMOTED` (aucun build promu), `N3_CREDENTIALS_NONE_EXPOSED` (la configuration n'expose rien), sinon le code de la lecture échouée (`N3_CREDENTIALS_UNREADABLE` à défaut) ; jamais une valeur. |
| Stockage, corrigé (v2.99.1) | La cause d'un échec de préparation des volumes que `STORAGE_PREPARATION_UNAVAILABLE` masque est journalisée par la plateforme ; le code rendu ne change pas. |

## 5 sexagies. v2.99.2 (en production depuis le 2026-11-18)

| Fonction | Ce qui change |
|---|---|
| Dépendances, corrigé (v2.99.2) | Une production de liste refusée ne gardait que son message ; elle garde sa livraison (la liste candidate, son outil, son nombre de paquets, ses sources), lisible par le client : GET /v1/apps/{app}/dependency-lists/{id}/delivery, `paas dependencies delivery` ID [-o FICHIER] ; les 5 dernières d'une app, 4 Mio compressée au plus. |
| Détection, corrigé (v2.99.2) | 128 manifestes et verrous au plus, sans recours, refusaient un monorepo ; `source.limits.input_files` porte ce nombre jusqu'à 1 024, et le refus nomme ce budget. |
| Installateur, corrigé (v2.99.2) | Une variable d'environnement posée à la main sur un objet, que son manifeste ne déclare pas, ne se voyait pas et aucune écriture ne la retirait ; le plan la nomme, avec le gestionnaire qui l'a écrite. |
| Dépendances, corrigé (v2.99.2) | Les listes que la plateforme produit (paas/dependencies/ et leur provenance) ne comptent plus dans le budget d'entrée du client, qu'elles faisaient dépasser au commit de la liste (`ENV_AUTO_INPUT_LIMIT`) ; elles ont leur budget à elles, la borne de leur production. |
| Cycle de vie, corrigé (v2.99.2) | Un compte déclaré (`lifecycle.accounts`) que l'instance ne détient pas est créé à toute transition (installation, mise à jour, redémarrage) ; il ne l'était qu'à l'installation. Un journal écrit avant garde les comptes déclarés, présumés créés. |
| Remise à neuf, corrigé (v2.99.2) | `reset-state` met de côté le journal d'installation par l'entrée de la plateforme, sans shell, quand elle mène le cycle de vie ; une image sans shell la refusait. |
| Recettes, corrigé (v2.99.2) | L'archive d'onnxruntime 1.29.1, que son éditeur ne sert plus, s'approvisionne depuis un miroir qui sert la même archive, au même SHA-256. |

## 5 unsexagies. v2.99.3 (en production depuis le 2026-11-18)

| Fonction | Ce qui change |
|---|---|
| Sécurité, cycle de vie, corrigé (v2.99.3) | Une étape HTTP qui passe (installation, comptes, contrôles) n'écrit plus le début de sa réponse au journal de l'app, seulement son statut, sa longueur et son type : une réponse de compte y portait le jeton de session du compte créé. Une étape refusée cite sa réponse masquée (membres sensibles d'un JSON, même imbriqués ; valeur d'un nom sensible ; valeur après Bearer ; mot en forme de jeton). Les quatre moteurs de cycle de vie ; effectif au prochain build de l'app. |
| Sécurité, paquets système, corrigé (v2.99.3) | Les clés d'hôte que génère la post-installation d'un serveur SSH ne restent plus dans une couche de l'image : le document des paquets dit ce qu'une installation écrit et qu'aucune image ne garde (removes), retiré dans la couche même de l'installation (document `packages.11`). |
| Remise à neuf, corrigé (v2.99.3) | `reset-state` d'une app dont l'image précède 2.99.2 met de côté son journal par le shell, comme avant 2.99.2 ; l'entrée de ces images ne connaît pas la commande journal, et la remise à neuf s'arrêtait à cette étape (`STATE_RESET_JOURNAL_RUN`), rien vidé, l'app redémarrée. |
| Budget d'entrée, corrigé (v2.99.3) | Le plan des runtimes sans rendu propre (Python, JVM, statique) compte les listes que la plateforme produit dans leur budget à elles, plus dans celui du client, comme la détection depuis 2.99.2. |
| Liens et copies, corrigé (v2.99.3) | Un lien (`storage.links`) d'une app Go est jugé sur l'image servie (ses binaires et ses sorties gardées), plus sur l'arbre ; la racine d'un volume n'est plus admise comme destination d'une copie (`storage.seeds`), avec ou sans barre finale : le démarrage ne savait pas l'y faire. |

## 5 duosexagies. v2.100.0 (en production depuis le 2026-11-19)

| Fonction | Ce qui change |
|---|---|
| Ajout (v2.100.0) | Une app Go pose une sortie de son build à une cible sous /app (`build.go.outputs` : path dans l'arbre de la copie de build, target sous /app) : les dossiers qu'un serveur cherche à côté de son binaire (i18n, templates, fonts), l'interface construite d'un frontal (webapp/channels/dist → client). 32 au plus ; une cible qui recouvre un binaire, une sortie gardée à son chemin ou une autre cible est refusée et nommée ; aucune pour un site WebAssembly. Sans l'option, le plan est celui d'avant. |
| Processus, corrigé (v2.100.0) | Le programme d'un paquet système déclaré (sshd d'openssh-server) qu'un processus Python lance par son nom part par son chemin absolu, trouvé sur le chemin de la commande : OpenSSH 10 refuse un nom nu et la release bouclait (`TECHNICAL_REQUIRED_PROCESS_EXITED_0`). Effectif au prochain build de l'app. |
| Relais local d'un service (`local_endpoint`), corrigé (v2.100.0) | Une requête plus grosse que ce que TLS prend d'un coup échouait (`RELAY_WRITE`) ; le relais attend que TLS la prenne, et un client parti pendant cette attente ferme la session au lieu de la faire tourner. Effectif au prochain build de l'app. |
| Sécurité, cycle de vie, corrigé (v2.100.0) | La sortie d'une commande citée au journal de l'app (passée ou en échec) est masquée comme une réponse (2.99.3) ; une valeur objet ou liste sous un nom sensible est masquée entière, même dans un JSON coupé. Les entrées Python, PHP et Ruby ; effectif au prochain build de l'app. |
| Budget d'entrée, corrigé (v2.100.0) | Les listes sous `paas/dependencies/` ne gardent leur budget propre qu'avec une provenance que la plateforme a écrite pour l'app, confirmée en base à son admission ; sinon elles comptent dans le budget du client. |
| Liens d'une app Go, corrigé (v2.100.0) | Un lien est jugé sur l'arbre quand l'image peut servir plus que ses binaires (un site WebAssembly, une étape qui écrit sous /out), et sur les cibles posées par `build.go.outputs`. |

## 5 tresexagies. v2.101.0 (en production depuis le 2026-11-20)

| Fonction | Ce qui change |
|---|---|
| Volumes (v2.101.0) | Un volume réservé se libère à la demande de son app (`paas volumes:release` <nom> `--app` <app> `--confirm` <app>) : retiré de ses processus, qui redémarrent sans lui, sa réservation retirée et journalisée, le paas.xml peut ne plus le déclarer ; ses données restent dans le volume, avec son nom et son point de montage, jusqu'à sa suppression ; les releases construites avec lui ne se redéploient plus. Le refus `ENV_STORAGE_RESERVED_VOLUME_CHANGED` nomme ce remède. |
| pnpm (v2.101.0) | Un projet de `build.node.projects` s'installe juste après une étape nommée (`build.node.projects_after`), dans le build et dans les tests : un dossier file: que son verrou recopie est alors construit ; les autres projets s'installent avant les étapes, comme avant. |
| Ports (v2.101.0) | Le tunnel de la plateforme publie un port d'une app sur une adresse publique (partagée, une app par port, ou propre, `PAAS_TUNNEL_PUBLIC_POOL`) vers son adresse privée et le même port, sans changer la source : l'app voit l'adresse réelle de son client ; TCP et UDP, un port ou une plage ; l'accord de l'opérateur (`--public`, `--dedicated`) l'ouvre ; un agent sur chaque nœud applique les règles. |
| Ports (v2.101.0) | Tout port de 1 à 65535 se déclare (`tcp_ports[].port`), SSH 22 compris ; jusqu'ici, au-dessous de 1024, une liste fixe seule. |
| pnpm, corrigé (v2.101.0) | Un dossier file: d'un verrou peut être à côté de son projet dans le dépôt (../sdk), jamais hors du dépôt ni par un lien ; la préparation refusait tout .. (`PNPM_LOCAL_PATH_INVALID`). |
| Plan hors ligne, corrigé (v2.101.0) | `paas config plan` lit les fichiers des projets pnpm que la configuration nomme, à tout niveau, comme le plan de la plateforme (`ENV_AUTO_INPUT_INCOMPLETE` sur un verrou à deux niveaux). |
| Go et Yarn, corrigé (v2.101.0) | Une étape du frontal peut poser la version de son projet (yarn version `--new-version` <version> `--no-git-tag-version`), comme l'amont avant son build ; elle était refusée (`ENV_YARN_STEP_SCRIPT`). |
| Catalogues de sécurité, corrigé (v2.101.0) | Nginx 1.30.7, Go 1.27.4 (avec la bibliothèque acl pour cgo), PHP 8.4.28 et 8.5.13 (l'iconv de GNU libiconv conservé), leurs images scannées sans faille HIGH ni CRITICAL. |

## 5 quattuorsexagies. v2.101.1 (en production depuis le 2026-11-20)

| Fonction | Ce qui change |
|---|---|
| Ports, corrigé (v2.101.1) | Le tunnel de la plateforme passe sur le nœud des adresses publiques : kube-proxy y jetait chaque connexion traduite vers l'adresse privée d'une app sans pod sur ce nœud ; l'agent du tunnel l'y accepte avant, et l'app reçoit ses clients, leur adresse réelle conservée (mesuré en UDP et en TCP). |

## 5 quinquesexagies. v2.101.2 (en production depuis le 2026-11-20)

| Fonction | Ce qui change |
|---|---|
| Documentation, corrigé (v2.101.2) | Le schéma du paas.xml décrit `tcp_ports[].port` tel qu'il est depuis 2.101.0, de 1 à 65535, SSH 22 compris, ouvert sur l'adresse privée de l'app ou publié par le tunnel ; il citait encore la liste d'avant. |

## 5 sexsexagies. v2.102.0 (en production depuis le 2026-11-20)

| Fonction | Ce qui change |
|---|---|
| Composants (v2.102.0) | Un service `tunnel` dans les `services` du paas.xml (`services.<nom>.type` `tunnel`, ses `ports`, `address` `shared` ou `dedicated`) demande la publication de ports de l'app par le tunnel de la plateforme, comme on déclare mysql ou pgsql ; la demande s'inscrit avec chaque port au déploiement, l'exploitant l'accorde (`tcp-port-approve --public` ou `--dedicated`) et `paas apps info` la montre ; rien ne s'ouvre sans son accord. |
| Go (v2.102.0) | `build.node.install_scripts` s'applique au frontal npm ou pnpm d'un build Go : les scripts d'installation déclarés tournent après l'installation hors ligne et avant le build, comme pour une app npm ou pnpm ; un frontal Yarn ou Bun le refuse par son nom. |
| Installation (v2.102.0) | Sur chaque nœud, le kubelet et les ports de santé de kube-proxy n'écoutent que sur l'adresse privée (`bind-address`, `nodeport-addresses`), et Cilium n'ouvre plus Hubble ni les métriques de son opérateur et de son Envoy ; l'étape 2 lit l'adresse de chaque kubelet ; `scripts/host/sync-k3s-listen.sh` les pose sur une installation en service. |
| pnpm, corrigé (v2.102.0) | Les correctifs que cite `patchedDependencies` se lisent là où l'arbre les range, comme pnpm, vérifiés contre leur blob Git et comptés dans les budgets ; seul le dossier `patches/` était lu, et une montée déclarée était refusée (`ENV_PNPM_PATCH_UNREAD`). |
| Installation, corrigé (v2.102.0) | Les nœuds de travail déclaraient l'adresse de leur kubelet par un `kubelet-arg`, ce qui coupait la lecture des journaux de leurs pods et l'exécution d'une commande dans leurs conteneurs (le tunnel de k3s compose le kubelet à son `bind-address`) ; chaque nœud déclare `bind-address`. |
| Catalogues de sécurité, corrigé (v2.102.0) | PHP `php.34` (libxml2 2.13.9-r3) et Java `java.2` (OpenJDK 17.0.21.1, 21.0.13.1 et 25.0.5.1, Gradle 9.8.2 reconstruit) ; les recettes gardent leur nom, leurs images scannées sans faille HIGH ni CRITICAL. |

## 5 septemsexagies. v2.103.0 (en production depuis le 2026-11-21)

| Fonction | Ce qui change |
|---|---|
| npm (v2.103.0) | `build.node.toolchain_pins` = `served` sert par la recette les épingles d'outils d'un projet (`packageManager` de npm, `engines.node` et `engines.npm` de son package.json) qu'aucune recette ne sert : la copie de build les porte au Node et au npm de la recette, `engine-strict` reste actif, et le plan montre chacune, déclarée et servie ; l'arbre ne change pas. Pour une app npm et le frontal npm d'un build Go. |
| npm, corrigé (v2.103.0) | La plateforme complète un package-lock.json livré à espaces de travail ; ses espaces de travail, ses liens et ses archives Git restent ceux de l'arbre, seules les entrées sans `resolved` ni `integrity` reçoivent l'adresse et l'intégrité du registre, contrôlées à la livraison, et le plan la lit avec les déclarations de l'app ; un instantané du registre ne compte plus un espace de travail comme un paquet du registre. |
| npm, corrigé (v2.103.0) | Un pair que le verrou place hors de sa plage au fond du graphe, et que npm ne peut placer ailleurs, est gardé comme `npm ci` le garde dans son mode par défaut ; le plan n'exige plus `--legacy-peer-deps` pour lui (`ENV_NPM_LOCK_PEER_MISSING`). |
| Go, corrigé (v2.103.0) | Le plan d'un build Go qui porte le plan de son frontal a 256 Kio, comme ceux de .NET, Java et Mix ; il en avait 128 (`ENV_PLAN_LIMIT`). |
| Installation, corrigé (v2.103.0) | Les métriques du répartiteur d'adresses MetalLB, que sa version 0.16.2 lie à toutes les adresses du nœud, sont coupées par l'installateur, qui corrige le rendu de son chart ; son plan vérifie le réglage en service. |

## 5 octosexagies. v2.104.0 (en production depuis le 2026-11-21)

| Fonction | Ce qui change |
|---|---|
| Go (v2.104.0) | `build.node.archive_profile` = `large-browser-assets-v1` borne l'acquisition du frontend npm d'un build Go comme celle d'une app npm : 256 Mio par archive et 1 Gio au total, au lieu de 64 Mio et 512 Mio ; le frontend d'un autre gestionnaire (pnpm, Yarn, Bun) la refuse par son nom. Un refus d'acquisition nomme l'archive, la borne franchie et, tant qu'il n'est pas déclaré, ce profil : il revient alors à l'app. |
| Listes de dépendances, corrigé (v2.104.0) | Après une mise à niveau, la plateforme produit de nouveau, une fois, une liste qu'une version antérieure a refusée pour la même demande ; elle ne retient plus un push que sous la version qui a refusé, et nomme la production, sa date et sa version. Le diagnostic d'une admission refusée mène par le fichier de l'app et sa cause. `paas dependencies show` donne la version qui a fait chaque production. |
| Frontale, corrigé (v2.104.0) | `/favicon.ico` va à l'app dans les blocs qui la servent (son hôte, ses points d'entrée, ses domaines) : la frontale le rendait 204 avant tout contrôle, et le favicon d'une app n'était jamais servi. |
| Composer, corrigé (v2.104.0) | La révision d'un verrou (`composer_updates`, `composer_overrides`) passe outre la borne haute de PHP quand `build.php.composer_ignore_php_upper_bound` est déclaré, comme l'installation (`--ignore-platform-req=php+`) ; le refus de Composer nomme les paquets que leur PHP retient. |
| Go, corrigé (v2.104.0) | Un générateur (`go run <module>/<paquet>@<version>`) ou un outil (`go install`) d'un module que `build.go.module_updates` monte se lance à la version montée, que le go.mod du build requiert (`ENV_GO_STEP_UNRESOLVED`). |

## 5 novemsexagies. v2.105.0 (en production depuis le 2026-11-21)

| Fonction | Ce qui change |
|---|---|
| Python (v2.105.0) | Catalogues `2026.11.21.python.4` (3.12) et `2026.11.21.python.2` (3.14) : les images d'exécution portent la base des fuseaux horaires (`tzdata`), et une app qui lit un fuseau (`zoneinfo`) n'a plus à déclarer le paquet `tzdata` ; les images sont aux versions de sécurité du jour (libxslt, interpréteur 3.14, npm 11.21.3). |
| Réseau (v2.105.0) | Les Services des apps sont en IPv4 seule (`ipFamilyPolicy` `SingleStack`) ; un Service créé en double pile y revient à son déploiement suivant, en gardant son adresse IPv4. Une app qui écoute sur `[::]` reçoit toujours l'IPv4. |
| Python, corrigé (v2.105.0) | Les images de construction de ces deux catalogues sont mesurées (étiquettes de roues identiques à celles de leur version) : le plan refusait toute app sur eux (`ENV_PYTHON_TARGET_UNMEASURED`). |
| Tests, corrigé (v2.105.0) | La préparation et la commande des tests écrivent leurs fichiers temporaires (`TMPDIR`) dans `.paas-tests-tmp`, sur le système de fichiers de l'arbre, comme le build : un outil qui renommait un fichier temporaire dans l'arbre (le cache d'un bundler) échouait en `EXDEV`. La première ligne de la preuve (`paas builds test <build>`) dit quel `TMPDIR` a servi. |
| Tests, corrigé (v2.105.0) | Le refus d'une préparation des tests lit les lignes étiquetées d'un lanceur parallèle (`[shared] npm error …`) et nomme l'étape, l'espace de travail npm et l'erreur système qui l'a arrêtée ; une image de test sans `/bin/sh` est nommée (`tests_image_unusable`). |
| Composer, corrigé (v2.105.0) | La demande de production lit une liste Composer aussi à jour que le plan : une liste produite avant la v2.104.0 n'appelle plus une production que le plan ne refuse pas. |

## 5 septuagies. v2.106.0 (en production depuis le 2026-11-22)

| Fonction | Ce qui change |
|---|---|
| Sites publiés (v2.106.0) | `web.extensionless` = `html` (recette statique, et le dossier d'un build npm, pnpm, Yarn ou Bun avec `build.static`) : une adresse sans extension (`/about`) est servie par le fichier `about.html`, avant le dossier et avant le repli (`web.fallback`) ; une autre valeur est refusée (`ENV_STATIC_EXTENSIONLESS_INVALID`). |
| Healthcheck (v2.106.0) | `healthcheck.startup_failure_threshold` est raccordé pour toutes les recettes jusqu'au déploiement : une installation longue se déclare là, sans ralentir la sonde ; le plan refuse un budget (seuil × `period_seconds`, 10 s par défaut) au-delà des 600 s qu'un déploiement a pour être prêt. |
| pnpm (v2.106.0) | `pnpm-workspace.yaml` peut déclarer `minimumReleaseAgeStrict` (`true` ou `false`), à côté de `minimumReleaseAge`. |
| Plateforme, corrigé (v2.106.0) | Chaque image des workloads qu'applique l'installateur est épinglée par son empreinte. |
| PHP, corrigé (v2.106.0) | Un en-tête qu'une étape HTTP de l'installation déclare (`Host`, `X-Forwarded-Proto`…) remplace celui de même nom que pose l'entrée, quelle que soit sa casse : il était envoyé deux fois, et PHP joignait les deux valeurs. |
| CLI, corrigé (v2.106.0) | `paas apps delete` dit le délai de la corbeille avant sa confirmation, puis la date limite et `paas apps restore <uuid>` ; avec `--json`, il écrit un objet ; il prévient quand l'app ne sert aucun build. |
| Corbeille, corrigé (v2.106.0) | Une restauration juge la release que l'app servait comme un retour arrière (son scan vérifié à son build) : elle était refusée dès que ce scan avait plus de 24 heures (`admission_scan_expired`). |
| Secrets, corrigé (v2.106.0) | Un objet de compte de service Google (`gcp-service-account`) n'est relevé que s'il porte sa clé privée : un texte indicatif ou un commentaire qui cite le champ ne bloque plus le build, et son exception devient inutile. |
| source.ignore, corrigé (v2.106.0) | Un lien symbolique se déclare par la SHA-256 de son blob, le chemin qu'il vise (`printf %s CIBLE | sha256sum`) : ne le changez pas en fichier. Le refus nomme ce que l'arbre porte et sa SHA-256. |
| Plan, corrigé (v2.106.0) | Une liste de dépendances à produire ne masque plus le refus d'un Dockerfile déclaré qui a changé : `paas config plan` le nomme d'abord, la liste à côté, et rend le code 1 comme le push. |
| Déploiement, corrigé (v2.106.0) | Une lecture de la forge qui échoue un moment est refaite (3 essais) ; le refus final nomme l'appel et dit de relancer le déploiement, sans reconstruire. |
| Disque, corrigé (v2.106.0) | Les pods de la plateforme ont une classe de priorité et une requête de stockage local : un nœud à court de disque expulse d'abord les builds et les apps. |

## 5 unseptuagies. v2.106.1 (en production depuis le 2026-11-23)

| Fonction | Ce qui change |
|---|---|
| Plan, corrigé (v2.106.1) | Une configuration qui ne valide pas est nommée par `paas config plan` (son code, et le code de sortie 1), comme après un envoi : un lien symbolique que `source.ignore` déclare ne la cache plus derrière un refus « dépôt Git illisible » (code 2). |
| pnpm, corrigé (v2.106.1) | `source.limits.archive_files` atteint la préparation pnpm : un paquet de plus de 20 000 fichiers était refusé (`PNPM_UNPACKED_LIMIT`) malgré la limite déclarée. Le refus d'un paquet au-delà nomme la clé qui la relève (100 000 au plus). |
| Go, corrigé (v2.106.1) | La montée déclarée (`build.go.module_updates`) d'un module que le `go.mod` de l'amont remplace par lui-même reçoit ses lignes `go.sum` avant la lecture de la liste de build : elle échouait (`ENV_GO_MODULE_UPDATE_FAILED`, `go list -m all`). |

## 5 duoseptuagies. v2.106.2 (en production depuis le 2026-11-23)

| Fonction | Ce qui change |
|---|---|
| Plan, corrigé (v2.106.2) | À côté d'une liste de dépendances à produire, `paas config plan` joue les contrôles de `source.ignore` et `source.ignore_directories` : une empreinte fausse d'un fichier ou d'un lien est refusée d'abord (`ENV_SOURCE_IGNORED_CHANGED`, code de sortie 1), la liste à côté. Le plan sortait avec le code 3 de la liste seule. |
| Go, corrigé (v2.106.2) | La montée déclarée (`build.go.module_updates`) d'un module que le `go.mod` de l'amont remplace par lui-même relève le remplacement avant `go get` : les modules que sa nouvelle version fait monter reçoivent leurs lignes `go.sum`. Ils les manquaient (`ENV_GO_MODULE_UPDATE_FAILED`, `go list -m all`). |
| Python, corrigé (v2.106.2) | Un projet dont le `pyproject.toml` construit sa propre extension native (maturin avec son crate dans l'arbre, setuptools-rust avec `[tool.setuptools-rust]`) est refusé au plan, nommé (`ENV_PYTHON_NATIVE_EXTENSION_UNBUILT`) : la recette ne construit pas encore cette extension, et la release tombait au démarrage. |
| Yarn Berry, corrigé (v2.106.2) | Le correctif intégré de Yarn sur un paquet dont la source est un alias (`typescript` résolu en `@typescript/typescript6`) est lu hors ligne : le paquet de l'alias est téléchargé. Il était refusé (`ENV_YARN_BERRY_LOCK_PROTOCOL`). |
| PHP, corrigé (v2.106.2) | `build.php.composer_version` déclare la version de Composer que lance la plateforme (2.10.3), dans tous les modes : une autre est refusée, le refus nommant les deux (`ENV_COMPOSER_VERSION_UNPUBLISHED`). Hors de `composer-install-lock-v1`, elle était acceptée sans un mot. |

## 5 tresseptuagies. v2.107.0 (en production depuis le 2026-11-23)

| Fonction | Ce qui change |
|---|---|
| pnpm (v2.107.0) | `pnpm-workspace.yaml` peut déclarer `ignoreWorkspaceCycles` (`true` ou `false`), qui tait l'avertissement d'un cycle entre espaces de travail. Mesuré sans effet sur le verrou ni sur les paquets installés, sous pnpm 10.34.6, 11.28.2 et 12.11.2. |
| Secrets (v2.107.0) | `secrets.<NOM>.generate` = `base64url` tire `bytes` octets écrits en base64 URL-safe sans remplissage (43 caractères de `A-Za-z0-9-_` pour 32 octets) : la forme qu'attend une clé privée VAPID ou un jeton de lien. `base64` reste le base64 standard, avec `+`, `/` et `=`. |
| Comptes (v2.107.0) | Un compte déclaré par une commande (`accounts[].create`) peut déclarer `after_create`, la commande qui lui donne son rôle (argv absolu). paas-entry la lance une fois `create` réussie, une seule fois par compte : elle reprend après une interruption entre les deux, rien n'est rejoué au redémarrage, et un compte créé avant la déclaration la reçoit une fois. Refusée pour les entrées PHP, Python et Ruby. |
| PHP (v2.107.0) | `build.php.test_manifests` déclare un `package.json` d'outils de test (navigateur, accessibilité) que la recette n'installe ni n'exécute jamais, ses `dependencies` comprises. Il reste refusé s'il construit un frontal (un script `build`). |
| PHP (v2.107.0) | En `composer-locked-git-v1` et `-v2`, un `vendor/` commité sans `installed.json` est servi d'après son `installed.php`, lu comme une donnée (jamais exécuté) et comparé au `composer.lock` ; `ENV_PHP_VENDOR_LOCK_MISMATCH` nomme le fichier lu et le premier paquet qui diffère. |
| npm (v2.107.0) | La recette npm exécute `storage.writable` et `storage.removable`, comme PHP, y compris sous le `node_modules` installé : un dossier qu'un paquet supprime puis recrée se déclare dans `storage.removable`. Chaque chemin est vérifié dans l'image, à sa construction. Une erreur `EACCES` d'une app npm nomme désormais ces clés. |
| npm (v2.107.0) | `build.node.dependency_updates` et `build.node.dependency_overrides` valent aussi pour un verrou à espaces de travail : chaque instance est révisée où que le verrou la tienne, les espaces de travail et leurs liens restent tels quels ; une montée ou une version forcée qui vise un espace de travail est refusée, nommée. |
| Go, corrigé (v2.107.0) | Les tests lisent les modules vérifiés depuis leur proxy de fichiers ; la plateforme ne copie plus son `vendor/` dans l'arbre de l'app, où un test qui parcourt le module depuis son `go.mod` le lisait comme le code de l'app. Au-delà des bornes du proxy, la copie reste. |
| pnpm, corrigé (v2.107.0) | Avec `build.node.runtime_dependencies`, le verrou que lit l'installation de production est vérifié dès l'acquisition : pnpm 11 et 12 le revérifiaient hors ligne au build et échouaient (`ERR_PNPM_NO_OFFLINE_META`). |

## 5 quattuorseptuagies. v2.107.1 (en production depuis le 2026-11-23)

| Fonction | Ce qui change |
|---|---|
| Référence, corrigé (v2.107.1) | `build.php.test_manifests` (v2.107.0) a ses lignes mesurées pour les douze recettes, comme `build.php.development_manifests` : utilisable pour PHP, sans objet ailleurs. Seul le schéma la documentait. |
| Yarn Berry, corrigé (v2.107.1) | La montée d'un paquet (`build.node.dependency_updates`) dans un monorepo lit le `package.json` de chaque espace de travail, à toute profondeur (ni `node_modules`, ni `.yarn`, ni `paas`). Au-delà de deux dossiers, Yarn échouait (« Workspace not found »). |
| Déploiement, corrigé (v2.107.1) | Une release d'une autre image remet les réplicas déclarés d'un Deployment que la plateforme avait laissé à 0 sans raison de l'y garder (la quarantaine d'une première release) : l'app restait arrêtée, jugée prête. Un zéro voulu (client, suspension, maintenance, mise en veille, quota) reste. Audité (`app.zero_lifted`). |
| Réanalyse des images servies, corrigé (v2.107.1) | Une faille d'un composant que seul un SBOM embarqué dans l'image déclare (le `pkg_resources` de setuptools 70.3.0 que pip embarque) n'est plus comptée au client ni dans ses correctifs. Elle est montrée à part, avec le fichier qui la déclare, sa couche et son remède : la republication de la recette. `paas apps security-updates` la dit sur sa ligne. |
| Yarn Berry sur Node 22, corrigé (v2.107.1) | Le catalogue `2026.11.23.node-yarn-berry-22.2` publie Yarn 4.18.0, à côté de 4.17.1 et 4.18.1, dans la recette `node-22.23.4-yarn-berry-v2`. Un projet qui l'épingle (`packageManager`) était refusé (`ENV_YARN_BERRY_VERSION_UNPUBLISHED`) ; il déclare ce catalogue et `package_manager_version` 4.18.0. |

## 5 quinseptuagies. v2.107.2 (en production depuis le 2026-11-24)

| Fonction | Ce qui change |
|---|---|
| Restauration, corrigé (v2.107.2) | Une restauration refusée une première fois (un pod encore en démarrage) laisse l'app restaurable avec la même clé : `paas apps restore` repart. Elle restait en `illegal_recovery_transition` jusqu'à la fin de la rétention. Les charges reprises sont jugées sur deux observations des mêmes pods ; un refus les arrête de nouveau ; la purge attend une restauration en cours. `paas apps inspect-deleted` montre la dernière restauration et son code. |
| Yarn Berry, corrigé (v2.107.2) | La montée d'un paquet (`build.node.dependency_updates`) produit sa liste quand le verrou applique des correctifs (`patch:` et `.yarn/patches/`) : le producteur ne les recevait pas (`ENOENT`). Le plan hors ligne (`paas config plan`) lit les manifestes des espaces de travail comme la plateforme, à toute profondeur : il refusait ce qu'elle admet (`ENV_AUTO_INPUT_INCOMPLETE`). |
| Node 24, corrigé (v2.107.2) | Les six recettes Node 24 servies (npm, pnpm et pnpm libraries, Yarn classique, Yarn libraries, Yarn Berry) passent de Node 24.20.0 à 24.22.3, catalogues du 2026-11-24 ; la ligne pnpm libraries sert l'image Wolfi avec OpenSSL 3. La version mineure reste exacte : une app qui déclare 24.20.0 sur ces lignes se redéclare en 24.22.3 (`build.runtime_version`, `build.node.version`, la recette et le catalogue) ; la mise à jour de sécurité réécrit désormais aussi `build.node.version`. |
| Yarn Berry sur Node 24, corrigé (v2.107.2) | La recette `node-24.22.3-yarn-berry-v1` (catalogue `2026.11.24.node-yarn.4`) publie Yarn 4.18.0. Un projet dont `engines.node` n'admet sur Node 24 que 24.22.3 ou plus (« >=24.22.3 <25 ») n'avait aucune recette Yarn Berry. |
| Bun, corrigé (v2.107.2) | La recette `bun-1.4.4-v1` (catalogue `2026.11.24.bun.3`) sert ses images sur le Node 24.22.3 de Wolfi. Elle portait `nodejs-24` 24.22.2, une faille HIGH corrigée en 24.22.3. Ses images sont à 0 CRITICAL et 0 HIGH. |

## 5 sexseptuagies. v2.107.3 (en production depuis le 2026-11-24)

| Fonction | Ce qui change |
|---|---|
| Tests du locataire (Go à frontal pnpm), corrigé (v2.107.3) | La préparation du frontal tourne dans un shell à part, comme son étage du build : son `PATH` n'atteint plus la partie Go, dont `go list` s'arrêtait sur « env: can't execute 'go' ». Une app Go à frontal pnpm qui déclare des tests (`build.test.command`) était refusée au stage test (`tests_unavailable`). |
| Tests du locataire, corrigé (v2.107.3) | Le `/tmp` du pod de test a le bit collant (1777), et le `HOME` et les caches du locataire sont à lui (0700). Un module natif qui vérifie son dossier de cache (`@swc/core` 1.16) refusait le 0777 d'avant, et la préparation des tests échouait (`tests_unavailable`). |
| Corbeille, corrigé (v2.107.3) | La purge d'une app supprimée juste après son build reprend après deux minutes, et non une heure, quand elle n'a trouvé que des objets encore en cours de suppression (le TaskRun et les pods du build). |
| Listes de dépendances produites, corrigé (v2.107.3) | Forgejo Actions est coupé : la plateforme construit et teste avec son propre pipeline. Sa lecture des workflows GitHub d'un dépôt paniquait à l'intégration d'une liste (erreur 500 sur la création de la PR), et la liste restait proposée (`paas dependencies list`). |
| Node, corrigé (v2.107.3) | Un Node que sa ligne ne sert pas est refusé en nommant la recette, son catalogue et le Node qu'elle publie : la version à déclarer (`ENV_NODE_BASE_PARAMETERS_INVALID`). Un frontal pnpm en Node 24.20.0 ne retombe plus sur la ligne Node 22, dont le refus sur ses versions de pnpm (`ENV_PNPM_MANAGER_PIN_REQUIRED`) trompait. |
| Restauration, corrigé (v2.107.3) | Une requête refusée après la fin de la restauration qu'elle continuait n'écrit plus son code sur l'opération réussie : `paas apps inspect-deleted` montrait `last_restore` « succeeded » avec ce code. |

## 5 septemseptuagies. v2.107.4 (en production depuis le 2026-11-24)

| Fonction | Ce qui change |
|---|---|
| Node 24, ligne npm, corrigé (v2.107.4) | La recette `node-24.22.3-npm-source-v2` construit et teste sur la chaîne v10 (catalogue `2026.11.24.node-npm.7`), qui porte `make` et npm à son chemin habituel. Un frontal dont le script de build (`build.node.build_script`) appelle `make`, et le frontal d'une recette Ruby, échouaient au build sur la chaîne v9. |
| Frontal PHP construit après Composer, corrigé (v2.107.4) | Avec `build.frontend.after_composer`, Node et sa bibliothèque C viennent du runtime Debian minimal de la recette npm, npm de sa chaîne. Sur une image PHP Alpine, le build échouait sur des chemins Debian que la chaîne Wolfi n'a pas (`/usr/lib/x86_64-linux-gnu`, `ldd`, npm). |
| Go à frontal Node, corrigé (v2.107.4) | Les catalogues `2026.11.24.go.18` (Go 1.27) et `2026.11.24.go126.5` (Go 1.26) préparent et testent le frontal sur Node 24.22.3, celui de sa recette Node. Un frontal npm qui exigeait Node 24.22.3 échouait à ses tests sur Node 24.20.0 (`EBADENGINE`) : déclarer `build.catalogue` `2026.11.24.go.18` (ou `go126.5`). |
| Go 1.26, recettes git, corrigé (v2.107.4) | Les trois recettes git du catalogue `2026.11.24.go126.5` servent le runtime git `bash-v4` (libexpat1 2.10.0), celui de Go 1.27 ; `bash-v3` portait deux HIGH de libexpat1. |
| Yarn, classique et berry, corrigé (v2.107.4) | Le plan d'un monorepo a l'enveloppe élargie (128 Kio), comme celui de pnpm. Une fois sa liste produite, le plan d'un monorepo Yarn berry était refusé `ENV_PLAN_LIMIT`. |
| Corbeille, corrigé (v2.107.4) | Toute étape de la purge laissée sans erreur sur des objets encore en cours de suppression (un volume) reprend après deux minutes, cinq fois au plus, puis toutes les heures. Une app restait listée une heure après son délai. |

## 5 octoseptuagies. v2.107.5 (en production depuis le 2026-11-24)

| Fonction | Ce qui change |
|---|---|
| Node à côté d'une liste à produire, corrigé (v2.107.5) | Quand la plateforme doit produire la liste de dépendances d'une app (verrou absent ou à réviser) et que la ligne npm ne sert plus le Node déclaré (`build.node.version`), le plan nomme d'abord le Node à déclarer (`ENV_NODE_BASE_PARAMETERS_INVALID`), puis la liste. La liste était produite, puis le plan refusé sur le Node. Une app pnpm ou Yarn reste lue sur sa propre ligne. |
| Correction de sécurité d'une app Go à frontal Node, corrigé (v2.107.5) | Quand le catalogue de la correction prépare et teste le frontal sur un autre Node de la même version majeure, la correction déclare aussi ce Node dans le paas.xml (`build.node.version`). Le plan corrigé était refusé sur un Node que ce catalogue ne sert plus. |
| Ruby 4.0, corrigé (v2.107.5) | La recette `ruby40-bundler-offline-v1` passe sur une ligne à elle, `ruby-bundler-4.0` (catalogue `2026.11.24.ruby40.1`), avec des images révisées sur libxslt 1.1.45-r8 (0 CRITICAL, 0 HIGH). Une app Ruby 4.0 était refusée au scan par libxslt 1.1.45-r5 (CVE-2026-125350) : déclarer `build.catalogue` `2026.11.24.ruby40.1`. Le catalogue `2026.11.05.ruby.11` reste servi tel quel. |
| npm à instantané publié, corrigé (v2.107.5) | Le refus `ENV_NPM_REGISTRY_SNAPSHOT_MISSING_VERSION` nomme l'entrée du verrou et l'identité qui manque à l'instantané (`build.node.registry_snapshot_sha256`). Il ne donnait que son code. |
| Exemples sur Node 24.22.3 (v2.107.5) | filebrowser, ghost, etherpad, cryptpad, nightscout et le squelette Node sont redéclarés sur Node 24.22.3 (catalogues `2026.11.24.go.18`, `2026.11.24.node.12` et `2026.11.24.node-npm.7`) : leur plan, leur build et leurs tests passent. filebrowser est en service (scan 0/0, avec deux `build.go.module_updates`). ghost, etherpad, cryptpad et nightscout sont refusés au scan par des failles de leurs propres dépendances : il faut une version majeure de l'app, ou une exception CVE. Pour cryptpad et nightscout, les correctifs de la même version majeure sont refusés à côté d'un instantané publié (`ENV_NPM_DEPENDENCY_UPDATE_COMBINED`). |

## 5 novemseptuagies. v2.108.0 (en production depuis le 2026-11-25)

| Fonction | Ce qui change |
|---|---|
| npm à instantané et correctif publiés (v2.108.0) | `build.node.dependency_updates` et `dependency_overrides` valent aussi à côté d'un instantané du registre (`build.node.registry_snapshot_sha256`) et d'un correctif de verrou publiés (`build.node.lock_patch_sha256`) : la révision part du verrou qu'ils complètent et corrigent, et la build installe la liste produite telle quelle. La liste nomme ce verrou par son empreinte : après un autre instantané ou un autre correctif, elle est produite de nouveau. Jusqu'en v2.107.5, ces montées étaient refusées (`ENV_NPM_DEPENDENCY_UPDATE_COMBINED`). |
| Versions forcées en Bun (v2.108.0) | `build.bun.dependency_overrides` (`nom@X.Y.Z`, 64 au plus, un par paquet), comme en npm : chaque instance du paquet passe à cette version, dépendance directe comprise, et le plan montre chaque plage qu'elle quitte. La copie de build la déclare là où Bun 1.4.4 lit les overrides : `overrides` du package.json, ou `resolutions` quand l'app n'a que lui (Bun lit l'un des deux, jamais les deux). Un paquet que l'app fixe déjà, ou qu'elle monte, est refusé, nommé. Pour corriger une instance dans sa ligne : une montée. |
| Versions forcées en pnpm (v2.108.0) | `build.node.dependency_overrides` vaut aussi pour une recette pnpm servie. La copie de build déclare chaque version là où son pnpm lit les overrides : pnpm 11 et 12, `overrides` de pnpm-workspace.yaml (créé au besoin, le reste du fichier intact) ; pnpm 10, `pnpm.overrides` de package.json, ou pnpm-workspace.yaml quand lui seul en déclare. Un `overrides` écrit en flux dans pnpm-workspace.yaml est refusé : l'écrire en bloc. Chaque instance, de toute ligne, passe à la version : pour corriger une instance dans sa ligne, une montée. |
| PHP à frontal Node, corrigé (v2.108.0) | Le plan porte l'étage du frontal une seule fois, dans le Dockerfile, nommé par son empreinte ; il le portait deux fois et dépassait ce qu'une exécution transporte. `ENV_PLAN_LIMIT` dit comment le plan voyage (en clair ou compressé) et ce qui y pèse le plus. |
| Listes Bun produites, corrigé (v2.108.0) | La provenance d'une liste produite (`paas/dependencies.json`) est une entrée de la recette Bun : le plan la refusait (`ENV_AUTO_INPUT_INCOMPLETE`), et aucune liste Bun, montées comprises, n'atteignait le build. |
| pnpm 10 et ses overrides, corrigé (v2.108.0) | pnpm 10 lit les overrides de package.json (`resolutions`, puis `pnpm.overrides`) quand il en déclare, et ceux de pnpm-workspace.yaml seulement sinon (mesuré avec pnpm 10.34.6). Le plan tenait l'inverse et refusait un verrou juste (`ENV_PNPM_LOCK_OVERRIDES_MISMATCH`). |

## 5 octogies. v2.108.1 (en production depuis le 2026-11-25)

| Fonction | Ce qui change |
|---|---|
| PHP à frontal Node, corrigé (v2.108.1) | Le plan, l'image et le lancement portent une seule identité : la détection telle que le plan la porte, l'étage du frontal nommé par son empreinte. Depuis la v2.108.0, chaque build d'une telle app était refusé à son lancement (`ENV_AUTO_PLAN_CHANGED`). Un plan qui les séparerait est refusé au plan (`ENV_PLAN_IDENTITY_SPLIT`, un défaut de la plateforme). |
| Listes Bun produites, corrigé (v2.108.1) | La production ne retire plus d'entrée du verrou de l'arbre : Bun 1.4.4 le résolvait alors tout entier de nouveau et en changeait le format, et le plan refusait la liste. Une montée prend l'entrée de sa version ; les versions forcées passent par les overrides ; seuls les paquets déclarés changent. Une dépendance qu'un override de l'app tient hors de sa plage est nommée avec cet override. |
| Archives d'étiquette GitHub en npm, corrigé (v2.108.1) | La production garde une dépendance qu'une archive d'étiquette GitHub fournit (`build.node.git_archives`), comme le plan la lit ; elle la refusait (`ENV_DEPENDENCY_REQUIREMENT_INVALID`). |
| Versions forcées pnpm et correctifs, corrigé (v2.108.1) | Une production de versions forcées seules porte les correctifs du verrou ; elle était refusée sans détail (`ENV_DEPENDENCY_REQUEST_INVALID`). Chaque refus de la demande nomme ce qu'il refuse. |
| Révision pnpm, corrigé (v2.108.1) | pnpm 12 révise le verrou tel qu'il est : son `--fix-lockfile` dédupliquait tout l'arbre, et le plan refusait la liste. pnpm 10 et 11 gardent leur méthode ; chaque liste révisée est vérifiée à jour pour les fichiers du build avant d'être livrée. |
| Tas du résolveur pnpm, corrigé (v2.108.1) | Le résolveur pnpm a un tas à la mesure de la mémoire de son étape ; un monorepo de 4 011 paquets en manquait vers 1,9 Go, quoi que l'app déclare (`build.resources.node_heap_mb` reste celui de son build). |
| Montée npm d'un paquet que l'app fixe, corrigé (v2.108.1) | Une montée d'un paquet que les overrides de l'app fixent à une version ou une plage que la version déclarée quitte est refusée au plan (`ENV_NPM_DEPENDENCY_UPDATE_OVERRIDDEN`), l'override nommé : `npm ci` refusait le verrou au build. |

## 5 unoctogies. v2.108.2 (en production depuis le 2026-11-25)

| Fonction | Ce qui change |
|---|---|
| Listes pnpm 12 livrées, corrigé (v2.108.2) | Le producteur compte les paquets du verrou comme le plan, sans le document d'environnement que pnpm 12 écrit en tête : la livraison d'une liste pnpm 12 était refusée (nombre de paquets annoncé différent de la liste). |
| Installation PHP rejouée, corrigé (v2.108.2) | Une étape de l'installation propre de l'app (`lifecycle.install_http` ou commande PHP) en échec reste à faire : au démarrage suivant, l'installation est rejouée, et les contrôles `ready` ne valent plus preuve de cette installation. L'app n'est plus servie à moitié installée ; tant que l'étape échoue, son erreur la nomme. |
| Release adoptée après un refus, corrigé (v2.108.2) | Une release que la porte de stabilité a refusée (`crashloop`) et qu'un rapprochement adopte ensuite (conteneurs web prêts, sans redémarrage pendant la fenêtre de stabilité) le dit : `release.rehabilitated` dans la piste de l'app, `current_release.adopted` dans sa fiche (heure, raison, preuve, erreur levée), une ligne `adopted` dans `paas apps info`. Elle passait en service sans rien dire, son erreur effacée. |
| Montées pnpm 12 face à des overrides en flux, corrigé (v2.108.2) | Sous pnpm 12, des montées seules, quand `pnpm-workspace.yaml` écrit ses `overrides` en flux et que la révision y épinglerait d'autres instances, sont refusées dès la demande de production, en nommant ces instances (`ENV_PNPM_DEPENDENCY_UPDATE_COMBINED`) : écrire les `overrides` en bloc, une entrée par ligne. Le plan les admettait et la production les refusait. |

## 5 duooctogies. v2.109.0 (en production depuis le 2026-11-26)

| Fonction | Ce qui change |
|---|---|
| Versions forcées limitées à un parent (v2.109.0) | `build.node.dependency_overrides` lit aussi `parent>nom@X.Y.Z` : seules les instances dont dépend une instance du parent passent à la version, les autres instances du paquet restent (npm : un override imbriqué sous le parent ; pnpm : le sélecteur `parent>nom`). En npm, `.>nom@X.Y.Z` limite la version à la dépendance du projet lui-même. Une instance qu'un autre paquet partage change aussi pour lui si sa plage l'accepte, sinon le refus le nomme (`ENV_NPM_DEPENDENCY_OVERRIDE_SHARED`) ; Yarn et Bun refusent cette forme, nommée. |
| Plan d'un gros build, corrigé (v2.109.0) | Le plan voyage une fois, dans une ConfigMap du run, au lieu de 34 copies dans le PipelineRun : au-delà d'environ 1,5 Mio, l'état du run ne s'écrivait plus et le build restait en cours pour toujours, ses étapes suivantes `pending`. Les étapes se lisent sur toutes les TaskRuns ; un run figé au-delà de son délai conclut sur sa tâche en échec. |
| Borne du plan, corrigé (v2.109.0) | Un plan est borné par ce qui le limite vraiment : la variable que lit son producteur (131 054 octets) et, compressé, ce que lisent les producteurs (64 Kio) ; le refus dit comment il voyage et ce qui pèse le plus. Jusqu'ici 45 056 octets. |
| Sortie d'un processus qui sert de nouveau, corrigé (v2.109.0) | Un processus déclaré qui sort en erreur puis, relancé, répond de nouveau prêt est la piste du client (son journal, `paas logs`), et non plus une capacité de l'entrée de la plateforme présumée manquante. |

## 5 tresoctogies. v2.109.1 (en production depuis le 2026-11-26)

| Fonction | Ce qui change |
|---|---|
| Versions forcées limitées à un parent, corrigé (v2.109.1) | La liste produite pour `parent>nom@X.Y.Z` (npm, pnpm ; `.>nom@X.Y.Z` en npm) est livrée puis relue par le plan : la v2.109.0 la refusait à la livraison (`ENV_DEPENDENCY_LIST_INVALID: paas/dependencies.json : lists[0].target`), le refus imputé au client. Une provenance que la plateforme compose et ne peut relire est son propre refus (`ENV_DEPENDENCY_DELIVERY_INVALID`). |
| Pair forcé en pnpm, corrigé (v2.109.1) | Forcer la version d'un paquet que d'autres ont pour pair (typescript) garde ces dépendants à leur version, une étiquette `next` comprise, et ce dont ils dépendent ; seul leur suffixe de pair change. Jusqu'ici pnpm les résolvait de nouveau, et la liste était refusée (`ENV_PNPM_DEPENDENCY_UPDATE_REVISION`). |
| Archive locale d'un projet pnpm, corrigé (v2.109.1) | Un projet dont un manifeste nomme une archive de l'arbre (`file:<chemin>.tgz`) est refusé avant toute production de liste, l'archive nommée par son chemin dans l'arbre (`ENV_PNPM_LOCAL_ARCHIVE_UNSUPPORTED`, côté plateforme) ; la production échouait, nommée par un dossier de travail. La production de ces listes viendra avec une version mineure. |
| Extension native Python, corrigé (v2.109.1) | Un backend de l'arbre qui appelle maturin (`build-system.requires`, `[tool.maturin]`, son crate dans l'arbre) est refusé au plan comme `build-backend = "maturin"` (`ENV_PYTHON_NATIVE_EXTENSION_UNBUILT`) ; il passait le plan, et la release tombait au démarrage. |

## 5 quattuoroctogies. v2.109.2 (en production depuis le 2026-11-26)

| Fonction | Ce qui change |
|---|---|
| Montées pnpm à côté de versions forcées, corrigé (v2.109.2) | Une montée déclarée d'un paquet qui a plusieurs releases dans le verrou monte de nouveau à côté de versions forcées. La v2.109.1 épinglait ce paquet pour la révision : sa montée ne bougeait pas, et la liste était refusée (`ENV_PNPM_DEPENDENCY_UPDATE_RANGE`). |
| Montée pnpm restée en dessous, corrigé (v2.109.2) | Une instance restée sous la version déclarée, qu'un projet tient et dont le spécificateur admet cette version, est un refus de la révision, imputé à la plateforme (`ENV_PNPM_DEPENDENCY_UPDATE_REVISION`). Celle que des paquets tiennent est refusée sans affirmer leur plage, que le verrou de pnpm ne porte pas (`ENV_PNPM_DEPENDENCY_UPDATE_RANGE`). Le refus affirmait une plage non lue et imputait la liste au client. |
| Montée Bun restée en dessous, corrigé (v2.109.2) | Le même contrôle lit la plage que chaque détenteur donne au paquet, que le verrou de Bun enregistre. Une plage qui admet la version déclarée est un refus de la révision, imputé à la plateforme (`ENV_BUN_DEPENDENCY_UPDATE_REVISION`) ; une plage qui la refuse reste du client, et elle est nommée (`ENV_BUN_DEPENDENCY_UPDATE_RANGE`). |
| Archive d'approvisionnement en parties, corrigé (v2.109.2) | L'archive d'approvisionnement de la release vient en parties de moins de 2 Gio chacune (`supply-vX.Y.Z.partN.tar`), la taille qu'admet un fichier joint à une release GitHub. L'installateur nomme sa première partie pour un chart que son dépôt ne sert plus. Sans effet sur un `paas.xml`. |

## 5 quinoctogies. v2.110.0 (en production depuis le 2026-11-26)

| Fonction | Ce qui change |
|---|---|
| Vendor livré sans verrou (v2.110.0) | `build.php.composer_lock_from_vendor` = `true`, en `composer-install-lock-v1`, monte un vendor livré sans composer.json ni composer.lock (l'archive d'une release). La plateforme dérive de `vendor/composer/installed.json` le verrou qui l'a installé et un composer.json de la racine, révise ce verrou pour `build.php.composer_updates` et reconstruit le vendor (`composer_rebuild_committed_vendor`), l'autoload de la racine lu dans les cartes livrées. Une montée que Composer ne peut faire seule nomme le paquet à monter avec elle. La provenance nomme l'inventaire : la liste produite est périmée s'il change. |
| Archives d'un projet pnpm (v2.110.0) | Les archives de l'arbre que nomment les manifestes et le verrou pnpm (`file:<chemin>.tgz`) voyagent jusqu'au résolveur, lues au commit admis : une liste se produit pour un projet qui en a (conversion, montées, versions forcées). Elle était refusée avant toute production. |
| `build.env` en Rust (v2.110.0) | La recette Rust exécute `build.env` pour toutes les compilations de son build et pour ses tests : `CFLAGS`, `CXXFLAGS`, que lisent le C et le C++ des crates (un crate `-sys` dont le C ne compile pas en C23, la norme par défaut de son GCC). 16 variables au plus ; un nom que la recette, le chargeur ou la plateforme posent, ou une valeur hors de la règle, est refusé (`V2_VALUE_INVALID` sur `build.env.<nom>`). |
| Formulaire relu, envoyé après une pause (v2.110.0) | Une étape HTTP qui relit un formulaire l'envoie 2 s après l'avoir lu, comme une personne, sans prendre la dernière seconde du budget de sa séquence (entrées PHP, Ruby et paas-entry). Un envoi reçu par un 200 au corps vide est nommé par le refus qui suit. Le minuteur anti-robot d'une app répondait à un envoi plus rapide par une page vide, que l'étape prenait pour sa réussite. |
| Enveloppe d'un plan pnpm, corrigé (v2.110.0) | Un plan pnpm a l'enveloppe de 256 Kio des plans à frontal, au plan et au producteur ; le refus de l'enveloppe dit la taille, la borne, le transport et ce qui pèse. Jusqu'ici 128 Kio, et le refus ne disait que son code (`ENV_PLAN_LIMIT`). |
| Pair facultatif forcé en pnpm, corrigé (v2.110.0) | Une version forcée d'un paquet que seuls des pairs facultatifs demandaient peut le retirer du verrou ; la révision le dit (« X → aucune ») au lieu de refuser toute la liste. |
| Frontal PHP d'une feuille de style, corrigé (v2.110.0) | Un frontal construit (`build-node-v1`) qui ne produit qu'une feuille de style (postcss, Tailwind) passe la vérification de ses sorties : au moins un script ou un style construit, une sortie vide toujours refusée. Un script et un style étaient exigés. |

## 5 sexoctogies. v2.110.1 (en production depuis le 2026-11-27)

| Fonction | Ce qui change |
|---|---|
| Vendor livré sans verrou : ce que la racine remplace, corrigé (v2.110.1) | Avec `build.php.composer_lock_from_vendor`, le `replace` de la racine qu'`installed.php` inscrit passe dans le composer.json dérivé : Composer n'ajoute plus les paquets que la racine remplace, et la révision ne refuse plus la liste. Une liste produite d'une autre dérivation est à reproduire (`ENV_DEPENDENCY_LIST_TO_PRODUCE`), jamais refusée. |
| Chart de mysql-operator, corrigé (v2.110.1) | L'installateur lit le chart de mysql-operator 2.3.1, que son dépôt ne sert plus, dans l'archive d'approvisionnement qui le porte (`archive_member`) : l'installation hors ligne ne le télécharge plus. |
| `build.php.composer_lock_from_vendor` mesurée (v2.110.1) | La référence mesure l'option : utilisable en PHP, sans objet ailleurs. |
| Verrou Ruby d'un arbre de modules, corrigé (v2.110.1) | Le verrou que la plateforme produit part de 128 fichiers au plus : chaque `Gemfile`, les parties qu'il évalue (`Gemfile.<nom>`, par exemple `Gemfile.modules`, sauf un verrou), les gemspecs. Une gem prise sur GitHub à un commit se résout. Un refus de Bundler (`ENV_DEPENDENCY_RESOLUTION_FAILED`) cite son erreur et la ligne du `Gemfile`, plus sa pile. |
| `install.py test` au fil des tests, corrigé (v2.110.1) | La commande dit chaque test à sa fin, sur la sortie d'erreur : une commande coupée par une limite de temps laisse ses tests terminés. |

## 5 septoctogies. v2.111.0 (en production depuis le 2026-11-28)

| Fonction | Ce qui change |
|---|---|
| Migrations appliquées par l'installateur (v2.111.0) | L'étape du plan de contrôle applique ses migrations avant de le déployer. Une base vide reçoit la référence puis chaque migration ; une base en service, chaque migration que `_sqlx_migrations` ne tient pas, sous le rôle des tables, inscrite comme sqlx l'inscrit. Une migration posée à la main est inscrite sans être rejouée : par ses objets, ou sur la parole de l'opérateur (`--migrations-applied-through`). `verify` refuse un registre incomplet. |
| Versions forcées en Yarn berry (v2.111.0) | `build.node.dependency_overrides` (`nom@X.Y.Z`) vaut aussi pour Yarn berry. La production écrit les versions forcées en `resolutions` du `package.json` du projet, que la copie de build porte ; chaque descripteur du paquet forcé est à sa version, rien d'autre ne bouge. Jusqu'ici refusé. |
| .NET 10.0.115 (v2.111.0) | Le catalogue `2026.11.27.dotnet.2` publie la recette `dotnet-10.0.115-v1` : le SDK 10.0.115 et les runtimes 10.0.15 tirés des archives officielles de Microsoft, chacune vérifiée par son SHA-512 publié. C'est la mise à jour de sécurité de `dotnet-10.0.114-v1` (CVE-2026-114149). |
| Montées Go sur un arbre vendorisé (v2.111.0) | Une montée déclarée (`build.go.module_updates`) sur un arbre vendorisé reconstruit son `vendor/` depuis le `go.mod` révisé, et le reçu de la préparation le dit. |
| Montées npm sur un verrou à compléter (v2.111.0) | Avec des montées déclarées sur un verrou dont des entrées sont à compléter, la plateforme complète le verrou, puis le révise pour les montées. |
| Version de Ruby du verrou produit, corrigé (v2.111.0) | Un verrou produit reçoit la version de Ruby servie une fois copié : le build ne refuse plus la version que portait le verrou produit. |
| PHP sur libxml2 2.13.9, corrigé (v2.111.0) | Le catalogue `2026.11.27.php.35` sert les dix-sept recettes de php.34 sur libxml2 2.13.9-r5 et expat 2.11.0. |
| SBOM porté par l'image, corrigé (v2.111.0) | Un fichier SBOM que porte l'image (une fixture de test, un document livré) n'est plus pris pour son inventaire : l'image est inventoriée par ce qu'elle installe. |
| Révisions pnpm 11 et 12, corrigé (v2.111.0) | Un pair câblé vers une version tenue n'est plus compté comme un paquet qui apparaît ; une révision de pnpm 11 ou 12 garde ce que tient le reste de l'arbre et lit chaque membre de l'espace de travail. |
| Montée Yarn berry sur sa ligne, corrigé (v2.111.0) | Une montée vise sa propre ligne, la plage de chaque descripteur ; les autres lignes du paquet ne bougent plus. |
| Refus nommés et plan Yarn, corrigé (v2.111.0) | Un refus du plan nomme toujours son code, son chemin et sa raison. Un plan Yarn, classique ou berry, a l'enveloppe de 256 Kio des plans pnpm : un plan admis ne dépasse plus l'enveloppe au build. |
| Cache de BuildKit borné, corrigé (v2.111.0) | Le cache de BuildKit est borné à 50 GiB par sa propre collecte ; le défaut gardait 10 % du disque par démon. |
| Copie de la base de vulnérabilités, corrigé (v2.111.0) | La copie s'écrit là où les scans la lisent, dans le projet public `scan-db`, en HTTPS vérifié et avec son propre robot. Jusqu'ici elle n'avait jamais réussi. |
| Node 26 officiel, corrigé (v2.111.0) | Le catalogue `2026.11.27.node26.3` sert `node-26.13.1-pnpm-workspace-v5` sur le Node 26.13.1 officiel de Node.js et son ICU embarquée (78.3, CLDR 48.0), comme la CI des apps ; le catalogue publie l'Intl de la recette. |
| Montées NuGet et NU1510, corrigé (v2.111.0) | La référence qu'ajoute une montée déclarée ne fait plus échouer la restauration là où un framework fournit le paquet (NU1510 sous `TreatWarningsAsErrors`). |

## 5 octooctogies. v2.111.1 (en production depuis le 2026-11-28)

| Fonction | Ce qui change |
|---|---|
| Montées refusées toutes nommées, corrigé (v2.111.1) | Un plan qui refuse des montées déclarées les nomme toutes, chacune en son diagnostic (son code, la montée, ce qui la retient), et non plus la première seule ; sans elles, le plan admet le reste de la liste. Pour npm, Yarn classique et berry, pnpm, Bun, Composer et Bundler. |
| Règle de confiance de pnpm nommée, corrigé (v2.111.1) | Quand une montée déclarée laisse une instance sous sa version et que le `pnpm-workspace.yaml` de l'arbre pose `trustPolicy: no-downgrade` sans exclure cette version, le refus nomme aussi cette règle, autre cause possible à côté de la plage de ce qui la demande. |
| Migrations refusées au plan de l'installateur, corrigé (v2.111.1) | Une migration que l'étape ne peut décider est « refused » au plan, comptée à part, et le plan sort en erreur ; le refus nomme `--migrations-applied-through N`, N la dernière migration posée à la main, et la plus récente migration dont les objets sont là. |
| Ruby 4.0.10, corrigé (v2.111.1) | Le catalogue `2026.11.28.ruby40.2` sert `ruby40-bundler-offline-v1` sur Ruby 4.0.10 et nginx-mainline 1.31.10, qui corrigent les failles de Ruby 4.0.9 et de nginx-mainline 1.31.8 ; une app sur ce catalogue déclare `runtime_version` 4.0.10. |

## 5 novemoctogies. v2.112.0 (en production depuis le 2026-11-28)

| Fonction | Ce qui change |
|---|---|
| Sous-module lu par la liste de ses fichiers (v2.112.0) | Un sous-module déclaré (`source.gitlinks`) se lit au plan par la liste de ses fichiers que la plateforme publie (`paas/dependencies/<chemin>/gitlink.json`, au commit déclaré : ses entrées et ses manifestes et verrous), produite au premier poussage comme une liste de dépendances. Un frontal Yarn d'un build Go qui vit dans un sous-module se planifie sans recopie ; le build vérifie que ce sont les fichiers du sous-module acquis. |
| Ramasse-miettes du registre (v2.112.0) | Le ramasse-miettes de Harbor rend la place des images supprimées. `paas-control-plane registry-gc` vérifie d'abord chaque image employée (services, déploiements gardés, catalogues), fait un essai à blanc, puis passe avec `--apply` ; le plan de contrôle fait ce passage chaque dimanche à 03:00Z après la vérification, réglable par `PAAS_REGISTRY_GC_PASSES=dry-run`. Trois mesures : place à rendre, images non vivantes, place rendue. |
| Extension native maturin (v2.112.0) | Une extension native de l'arbre construite par maturin (PyO3) se construit hors réseau, sur l'outillage Rust que publie le catalogue `2026.11.28.python.5`. |
| `build.python.packages` (v2.112.0) | Pose un dossier de l'arbre sous le nom de paquet que le backend de l'app installe (16 au plus) : l'app et ses commandes importent ce nom dans l'image servie. |
| Bibliothèques C, c.7 et c.8 (v2.112.0) | Le catalogue `2026.11.28.c.7` publie libigloo 0.9.5, construite hors réseau depuis l'archive de Xiph ; le catalogue `2026.11.28.c.8` sert les bibliothèques natives depuis l'index signé de Wolfi du 28/11, avec libxslt 1.1.45-r8. |
| Refus non coupés, corrigé (v2.112.0) | Le texte d'un refus n'est plus coupé à 1 000 caractères au milieu d'un mot : un refus seul en garde 4 096, et une coupe dit combien de caractères elle laisse. |
| Frontal Yarn d'un build Go, corrigé (v2.112.0) | Le refus d'un frontal Yarn sans son verrou nomme le verrou attendu, l'absence de projet déclaré, et le sous-module déclaré qui le porte. |
| Montée Gradle et force du build, corrigé (v2.112.0) | La montée déclarée d'un build Gradle l'emporte sur la version que force le script du build lui-même. |
| Montée Composer au-delà d'une exigence exacte, corrigé (v2.112.0) | Une montée au-delà d'une exigence exacte du `composer.json` racine est refusée au plan, la version forcée qui la permet nommée ; jusqu'ici la production de la liste échouait après le plan. |
| Entrées changées d'une fermeture, corrigé (v2.112.0) | Python et Node : le refus d'une fermeture publiée nomme chaque fichier d'entrée changé ou ajouté, et non plus le premier seul. |

## 5 nonagies. v2.112.1 (en production depuis le 2026-11-29)

| Fonction | Ce qui change |
|---|---|
| Liste d'un sous-module produite au poussage, corrigé (v2.112.1) | La liste des fichiers d'un sous-module déclaré (`paas/dependencies/<chemin>/gitlink.json`) se produit au poussage ; jusqu'ici sa production était refusée (`ENV_DEPENDENCY_REQUEST_INVALID: url`). |
| Montée Gradle et classpath lu à l'évaluation, corrigé (v2.112.1) | La montée déclarée d'un build Gradle l'emporte aussi quand le script du build résout un classpath pendant son évaluation (un manifeste de jar qui liste le classpath d'exécution) ; jusqu'ici l'image gardait la version que le script force. |

## 5 unnonagies. v2.112.2 (en production depuis le 2026-11-29)

| Fonction | Ce qui change |
|---|---|
| Commit de la liste d'un sous-module, corrigé (v2.112.2) | Le commit où la plateforme intègre la liste des fichiers d'un sous-module déclaré se construit : le plan de contrôle détecte l'arbre par cette liste, comme il le planifie ; jusqu'ici il refusait ce commit, que la CLI admet (`ENV_GO_FRONTEND_COMPOSITION_REQUIRED` pour un frontal Yarn dans le sous-module). |
| Refus de Composer, corrigé (v2.112.2) | Le refus d'une résolution donne d'abord le problème que Composer nomme (le paquet ou l'extension en cause), sans la liste des fichiers `.ini` de PHP, et dit sa coupe ; jusqu'ici il n'en gardait que la fin. |

## 5 duononagies. v2.112.3 (en production depuis le 2026-11-29)

| Fonction | Ce qui change |
|---|---|
| Diagnostic d'une release qui ne reste pas prête, corrigé (v2.112.3) | L'extrait du journal cite la fin de l'exécution du processus qui s'est arrêtée, lue pendant la fenêtre de stabilité, et non plus la réponse du kubelet pour une exécution qu'il ne sert plus ; sans journal lisible, le diagnostic le dit et renvoie à `paas logs`. Un processus déclaré qui s'arrête de lui-même en erreur (code 1 à 125), ses lignes à l'appui ou sans exécution lisible, est une piste côté client (`process_exited`, présumée) ; jusqu'ici la plateforme se présumait en faute. |

## 5 tresnonagies. v2.112.4 (en production depuis le 2026-11-30)

| Fonction | Ce qui change |
|---|---|
| Montée pnpm d'un paquet du catalogue de l'espace de travail, corrigée (v2.112.4) | Une montée déclarée (`build.node.dependency_updates`) d'un paquet que le catalogue tient (`catalog:`) est vérifiée dès le plan par la plage de ce catalogue ; une épingle exacte du catalogue y est refusée avec son remède (la version forcée, ou la montée de l'entrée du catalogue). La révision monte l'entrée, résolue de nouveau dans sa plage ; un refus de la révision nomme toutes les dépendances directes laissées en dessous et il est imputé à la plateforme. |
| pnpm 12 de l'arbre servi tel quel, corrigé (v2.112.4) | Les catalogues `2026.11.29.node.13` et `2026.11.29.node-libraries.8` publient chaque pnpm 12 de 12.12.0 à 12.24.0 : sur ces deux lignes, un arbre qui épingle l'un d'eux (`packageManager`, avec ou sans son `+sha512`) tourne sous son propre pnpm, et non plus sous 12.11.2. Une révision qui rebranche les pairs d'un paquet non monté est refusée comme telle, sans montée à déclarer. |

## 5 quattuornonagies. v2.112.5 (en production depuis le 2026-11-30)

| Fonction | Ce qui change |
|---|---|
| Liste pnpm produite fidèle au verrou, corrigé (v2.112.5) | Une liste de dépendances produite pour des montées ou des versions forcées garde, pour chaque paquet qu'elles ne touchent pas, l'entrée du verrou de l'arbre (`hasBin`, plages des pairs) : le binaire d'une dépendance n'y manque plus à un script d'installation déclaré. Une liste qui changerait une telle entrée est refusée à sa livraison, imputée à la plateforme. |

## 5 quinnonagies. v2.113.0 (en production depuis le 2026-11-30)

| Fonction | Ce qui change |
|---|---|
| Paquet npm placé dans l'arbre (v2.113.0) | `source.packages` place le dossier d'un paquet npm publié à sa version exacte (3 au plus) au lieu de le recopier dans l'arbre : la plateforme produit sa liste (l'archive du registre vérifiée par l'empreinte SHA-512 qu'il publie, ses fichiers, ses manifestes) puis, pour un projet pnpm placé sans verrou, son verrou, résolu par le pnpm que le build lance ; la préparation le place sans rien en exécuter. |
| Frontal pnpm sur Ruby 4.0 (v2.113.0) | `build.toolchains` nomme l'interface Node que l'arbre installe depuis son `pnpm-lock.yaml`, sans fermeture publiée ; `build.node.root` et `build.node.projects` pour des projets sous la racine ; le magasin vérifié à la préparation est posé en `/cache/pnpm` et installé sans réseau. |
| Composer 2.11.3 (v2.113.0) | Publiée à côté de 2.10.3 ; la version déclarée (`build.php.composer_version`) est celle que lancent le plan, l'acquisition et le build. |
| pnpm 12 sur toutes les lignes (v2.113.0) | Les catalogues `2026.11.30.node26.4`, `node-pnpm-22.2`, `go.19` et `go126.6` publient pnpm 12.12.0 à 12.24.0 ; un frontal qui en épingle un est servi par lui. |
| Gems jusqu'à 256 Mio (v2.113.0) | Une gem fait 256 Mio au plus, 1 Gio en tout (64 Mio par gem jusqu'ici). |
| Pair résolu par pnpm à la révision, corrigé (v2.113.0) | La révision d'une liste pour des montées ou des versions forcées admet un pair que pnpm résout sur un paquet que l'arbre tient (la clé de sa variante le nomme), même quand l'entrée gardée du verrou de l'arbre n'en déclare aucun. |
| Plans compressés plus grands, corrigé (v2.113.0) | Un plan compressé passe jusqu'à 131 054 octets de transport, au lieu de 64 Kio (`ENV_PLAN_TRANSPORT_LIMIT`). |
| Script d'installation sur une liste produite, corrigé (v2.113.0) | Son échec est nommé avec la liste (`ENV_INSTALL_SCRIPT_FAILED_ON_PRODUCED_LIST`, imputé à la plateforme) ; au plan, une liste pnpm d'avant la 2.112.5 qui a changé l'entrée d'un paquet non touché est nommée avec son remède. |
| Option citée dans un diagnostic, corrigé (v2.113.0) | Une option qu'un outil refuse est citée telle quelle dans l'extrait du journal ; les jetons restent masqués. |
| `@pnpm/exe` dans un verrou pnpm 12, corrigé (v2.113.0) | Le document d'environnement qui le nomme à côté de pnpm (même version) se lit comme l'environnement, au plan, à la préparation et à la production. |

## 5 sexnonagies. v2.113.1 (en production depuis le 2026-11-30)

| Fonction | Ce qui change |
|---|---|
| Entrée des apps, corrigé (v2.113.1) | Le plan de contrôle épingle l'image de paas-entry construite depuis l'entrée de la v2.113.0 : une option de ligne de commande qu'un outil refuse est citée telle quelle dans l'extrait du journal d'une commande de cycle de vie. |
| Racine Node d'exécution absente, corrigé (v2.113.1) | Une racine de `build.ruby.runtime_node.packages` absente de l'arbre construit est refusée par `ENV_TECHNICAL_NODE_RUNTIME_ROOT_MISSING`, la racine et la clé citées, imputé au client. |
| Frontal Go d'un catalogue ancien, corrigé (v2.113.1) | Le pnpm, le Bun et le Yarn berry d'un frontal se contrôlent sur l'image de préparation telle que la décrit la politique du catalogue nommé : un pnpm 12 que l'image ne porte pas est refusé au plan, avec le catalogue qui le porte, au lieu d'échouer à la préparation. |
| Liste produite pour une autre app, corrigé (v2.113.1) | Une liste de `paas/dependencies/` produite pour une autre app est refusée par son origine (`ENV_DEPENDENCY_LIST_ORIGIN_UNKNOWN`, avec ses deux remèdes) dès la lecture de sa provenance ; le plan hors ligne dit que l'origine se vérifie à l'envoi. |

## 5 septnonagies. v2.114.0 (en production depuis le 2026-12-01)

| Fonction | Ce qui change |
|---|---|
| PHP du composer.json, ajouté (v2.114.0) | `build.php.composer_php_from_recipe` résout la liste que la plateforme produit contre le PHP de la recette, et non contre celui que fixe `config.platform.php` du composer.json ; le verrou produit ne porte pas ce PHP, et Composer l'installe sur le PHP de la recette. Refusée là où elle est sans effet (`ENV_COMPOSER_PLATFORM_PHP_UNUSED`). |
| Version Python forcée, ajouté (v2.114.0) | `build.python.dependency_overrides` force une version au-delà d'une plage que l'app déclare elle-même (requirements, pyproject.toml, setup.cfg), dans la liste que la plateforme produit ; une plage d'un autre paquet tient, et pip la nomme (`ENV_PYTHON_DEPENDENCY_OVERRIDE_CONFLICT`). |
| Majeure forcée en npm, corrigé (v2.114.0) | Une version forcée d'une majeure reçoit les dépendances nouvelles qu'elle demande ; celle qu'un autre paquet tenait sous elle est montée là où il la résout. |
| Greffon de fusion Composer, corrigé (v2.114.0) | Les composer.json qu'inclut un greffon de fusion (wikimedia/composer-merge-plugin) sont lus après les entrées, et une révision du verrou reçoit leurs exigences fusionnées ; un `config.vendor-dir` écrit avec `./` en tête est admis. |
| Complétion du go.sum, corrigé (v2.114.0) | Ce que la complétion du go.sum monte par la sélection minimale, après les montées déclarées, est accepté et inscrit au reçu ; une baisse est refusée, chaque module nommé avec ses deux versions. |

## 5 octononagies. v2.114.1 (en production depuis le 2026-12-01)

| Fonction | Ce qui change |
|---|---|
| Scripts d'installation sur une liste produite, corrigé (v2.114.1) | Le lanceur des scripts d'installation déclarés reçoit la liste que la plateforme a produite après un séparateur : node ne la prend plus pour une de ses options, et le build ne s'arrête plus sur « node: bad option: --list=… » (code 9). |
| Autoload d'un greffon de fusion Composer, corrigé (v2.114.1) | La copie du composer.json sous laquelle le build installe le verrou porte l'autoload des composer.json qu'inclut un greffon de fusion (wikimedia/composer-merge-plugin), chaque chemin relatif à son fichier, comme le greffon le fusionne : les classes qu'ils déclarent sont trouvées sans que le build lance de greffon. |

## 5 novemnonagies. v2.115.0 (en production depuis le 2026-12-01)

| Fonction | Ce qui change |
|---|---|
| Module Go remplacé, ajouté (v2.115.0) | `build.go.module_replacements` remplace un module que le go.mod requiert par un autre chemin, à une release ou une pseudo-version (`module=remplaçant@version`, 16 au plus), avant les montées et l'acquisition : la branche maintenue d'un module abandonné, qui garde son API. Le reçu nomme chaque remplacement ; un module non requis, déjà remplacé ou monté est refusé (`ENV_GO_MODULE_REPLACEMENT_NOT_REQUIRED`, `ENV_GO_MODULE_REPLACEMENT_INVALID`). |
| Paquets système sur Node 24.22.3, ajouté (v2.115.0) | Une app Node 24.22.3 reçoit ceux de `runtime.packages` sur l'image jumelle que publie le catalogue des paquets ; la publication d'un catalogue de recettes refuse qu'une recette dont la ligne servait ces paquets passe sur une image sans gestionnaire de paquets ni jumelle publiée. |
| Mot de passe annoncé par une commande, corrigé (v2.115.0) | Un mot de passe qu'une commande annonce sous la forme « password is: … » (ou « was: ») est masqué dans les lignes de sortie que le journal de l'app cite, comme « password: … ». |
| Verrou Yarn berry en compression mixed, corrigé (v2.115.0) | La révision d'un verrou écrit en compression « mixed » (une clé de cache sans niveau) garde ce niveau ; la liste que la plateforme produit n'est plus refusée par son propre contrôle (`ENV_YARN_BERRY_LOCK_CHECKSUM`). |
| Paquet Composer servi par sa source Git, corrigé (v2.115.0) | La liste produite admet un paquet servi depuis sa seule source Git, à un commit d'une forge que l'acquisition lit (GitHub, Codeberg, GitLab), comme le build l'acquiert. |
| Révision Composer à plusieurs niveaux, corrigé (v2.115.0) | Le contrôle d'une révision admet ce qu'une release montée requiert à travers les paquets qu'elle ajoute, et le retrait de ce que la release quittée requérait à travers ceux qu'elle retire ; la liste que la plateforme produit n'est plus refusée (« … apparaît sans qu'un paquet monté le demande »). |
| Paquets qui retiennent une montée Composer, corrigé (v2.115.0) | Le refus d'une révision nomme les paquets du verrou qui retiennent chaque montée (« retenus par le verrou : … »), d'après `composer why-not`, pour déclarer aussi leur montée. |
| Paquet que pip préparait, corrigé (v2.115.0) | Le refus d'une résolution pip nomme le paquet que pip préparait (« pip préparait : … »). |

## 5 centies. v2.116.0 (en production depuis le 2026-12-01)

| Fonction | Ce qui change |
|---|---|
| Versions forcées des paquets Python de l'image, ajouté (v2.116.0) | `runtime.python_package_overrides` force la version d'un paquet de `runtime.python_packages` (`nom@version`, 8 au plus) au-delà de la plage qu'un autre paquet de la liste lui donne. La liste s'installe alors telle que déclarée, sans résolution, puis `pip check` ne doit nommer que ces versions ; tout autre conflit, ou une dépendance absente, arrête l'étape de finition (`ENV_RUNTIME_PYTHON_OVERRIDE_CONFLICT`). |
| Paquet Composer sans archive déplacé vers Codeberg ou GitLab, ajouté (v2.116.0) | `build.php.composer_moved` admet, pour un paquet sans archive, un dépôt de codeberg.org ou d'un hôte GitLab que l'acquisition lit, au commit du verrou ; le verrou dérivé du vendor livré, la liste produite et le build prennent ce dépôt. |
| Yarn 4.12.0, ajouté (v2.116.0) | Le catalogue des recettes Node sert la release 4.12.0 de Yarn berry (Node 24.22.3). |
| Module Go pour deux chemins, corrigé (v2.116.0) | Une version de module que Go utiliserait pour deux chemins de module (« used for two different module paths ») est refusée sous son propre code, `ENV_GO_MODULE_TWO_PATHS`, côté client, avec la marche à suivre ; jusqu'ici `ENV_GO_MODULE_UPDATE_FAILED`, présumé côté plateforme. |
| Paquet Go qu'aucun binaire n'atteint, corrigé (v2.116.0) | La préparation laisse hors du vendor un paquet introuvable qu'aucun binaire déclaré n'atteint (un paquet du module que seuls ses tests importent), et son reçu le nomme ; jusqu'ici elle le refusait (`ENV_GO_PACKAGE_UNRESOLVED`). |
| Contrôle HTTP interrompu par un signal, corrigé (v2.116.0) | Un signal d'arrêt reçu pendant les essais d'un contrôle HTTP nomme le contrôle, son dernier refus et l'attendu, puis le signal ; jusqu'ici le refus ne nommait que le signal. |
| Fichier de l'arbre absent au démarrage, corrigé (v2.116.0) | Un processus servi qui s'arrête sur un fichier de l'arbre que Node n'ouvre pas est classé côté client, le chemin nommé, avec la marche à suivre (`build.node.outputs` et `build.node.required_runtime_files`) ; jusqu'ici la cause était présumée côté plateforme. |

## 5 uncenties. v2.116.1 (en production depuis le 2026-12-02)

| Fonction | Ce qui change |
|---|---|
| Révision OpenSSL des recettes PHP, corrigé (v2.116.1) | Le catalogue des recettes PHP sert la révision OpenSSL 3.5.10-r0 des dix-sept recettes (2026.12.01.php.36), qui corrige CVE-2026-124709 : les images des recettes précédentes ne passaient plus le scan. |
| Fichiers générés d'un vendor livré, corrigé (v2.116.1) | Un vendor livré que la plateforme reconstruit depuis le verrou (`build.php.composer_rebuild_committed_vendor`) retrouve les fichiers qu'un paquet inchangé (même version, même commit) porte en plus de son archive, comme une classe générée à la publication ; l'autoloader optimisé les connaît et le reçu les nomme (`kept`). Un paquet monté prend son archive seule. |
| En-têtes du formulaire d'une étape HTTP, corrigé (v2.116.1) | Le GET qui lit le formulaire d'une étape POST porte les en-têtes déclarés de l'étape, sauf `Content-Type` ; dans paas-entry, un en-tête déclaré remplace celui de même nom que l'entrée pose. |

## 5 duocenties. v2.116.2 (en production depuis le 2026-12-02)

| Fonction | Ce qui change |
|---|---|
| Autoloader d'un vendor reconstruit, corrigé (v2.116.2) | Un vendor livré que la plateforme reconstruit depuis le verrou (`build.php.composer_rebuild_committed_vendor`) retrouve l'autoloader de tous les paquets de production du verrou. Depuis la v2.116.1, il ne gardait que ceux que requiert le composer.json racine : une racine qui inclut le composer.json de son cœur par un greffon de fusion s'arrêtait à l'installation sur une classe introuvable. |

## 5 trescenties. v2.117.0 (en production depuis le 2026-12-02)

| Fonction | Ce qui change |
|---|---|
| Extensions PHP dont Composer ignore l'exigence (v2.117.0) | `build.php.composer_ignore_extensions` nomme les extensions PHP (8 au plus) dont Composer ignore l'exigence, quand une distribution déclare une extension que la recette ne sert pas. La liste produite et le build les ignorent ; une déclaration sans effet, ou une extension que la recette charge déjà, est refusée. |
| Vendor livré mis à jour en place depuis le verrou révisé (v2.117.0) | `build.php.composer_update_committed_vendor` prend aussi le verrou que la plateforme révise pour des montées ou des versions forcées, y compris pour un vendor livré sans composer.json ni verrou (`build.php.composer_lock_from_vendor`). Seuls les paquets que la révision change sont acquis ; les autres restent ceux du vendor livré. |
| Paquet remplacé par un paquet publié sous un autre nom (v2.117.0) | En Yarn berry, `build.node.dependency_overrides` admet `nom=cible@X.Y.Z` : chaque instance de `nom` devient la version `X.Y.Z` de `cible`, installée sous le nom `nom`, pour un paquet renommé dont l'ancien nom ne reçoit plus les correctifs. npm, pnpm et Yarn classique refusent cette forme, nommée. |
| Révision d'un verrou dérivé d'un vendor, corrigée (v2.117.0) | La révision ne prend plus pour changé un paquet dont seul l'ordre des clés diffère. Un paquet que la plateforme n'acquiert pas était refusé alors que la montée déclarée ne le touchait pas. |
| Relais MySQL local, corrigé (v2.117.0) | La première connexion d'une app après le démarrage du serveur, son mot de passe pas encore en cache, passe : mysqlnd recevait 2054 ou attendait sans fin. Un compte que le serveur ne connaît pas reçoit 1045, et non plus 2006 quand le serveur lui donne sha256_password. |
| Installation de production Yarn berry sans les greffons du projet (v2.117.0) | L'image servie s'installe avec la configuration du projet, ses greffons en moins (Yarn 3 garde workspace-tools). Un greffon qui réinstallait le projet après elle y ajoutait les dépendances de développement. |

## 5 quatercenties. v2.117.1 (en production depuis le 2026-12-02)

| Fonction | Ce qui change |
|---|---|
| Relais MySQL des apps PHP, corrigé (v2.117.1) | Un compte que le serveur ne connaît pas reçoit 1045, et non plus 2006 (« MySQL server has gone away »), quand le serveur lui donne sha256_password ; un compte de sha256_password se connecte par le relais local (`services.<nom>.local_endpoint`). Le relais répond lui-même à la demande de clé RSA du client et ne transmet le mot de passe au serveur que dans TLS. |

## 5 quincenties. v2.118.0 (en production depuis le 2026-12-03)

| Fonction | Ce qui change |
|---|---|
| Ressource servie à l'adresse que le build demande (v2.118.0) | `assets[].served_url` : une ressource acquise sur un commit (adresse épinglée) est servie au build à l'adresse que l'outil demande, quand celle-ci diffère de l'adresse d'acquisition. Une adresse servie deux fois, ou une adresse d'acquisition sur une branche, est refusée. |
| Montée npm du projet servi à côté d'autres projets (v2.118.0) | `build.node.dependency_updates` et `build.node.dependency_overrides` révisent le verrou du projet servi à côté des projets que le build installe (`build.node.projects`) ; chaque projet garde son propre verrou. Les archives intégrées ou distantes restent refusées. |
| Montée npm dans la plage des overrides de l'app (v2.118.0) | Une montée d'un paquet que les overrides du package.json fixent pour toutes ses instances se lit dans la plage de l'override, comme npm l'installe, au plan comme à la livraison de la liste. Hors de cette plage, elle est refusée, nommée. |
| Chaîne d'outils Python 3.12 à OpenSSL 4.0.4 (v2.118.0) | Les étiquettes de roues de python-toolchain 3.12.16-wolfi-v5 sont mesurées : le catalogue `2026.12.02.python.7` la nomme, et les roues construites depuis leur source intègrent les bibliothèques d'OpenSSL 4.0.4. |
| Refus d'une bibliothèque d'exécution Node, corrigé (v2.118.0) | Le refus de `build.node.runtime_libraries` sur une recette qui ne la sert pas nomme les recettes qui la servent par leur forme (`node-24.X.Y-pnpm-workspace-v3`, `node-24.X.Y-yarn-classic-v2`) et leur ligne. Il citait des recettes 24.20.0 que les lignes ne publient plus. |

## 5 sexcenties. v2.118.1 (en production depuis le 2026-12-04)

| Fonction | Ce qui change |
|---|---|
| `build.node.runtime_exclude_paths` en pnpm (v2.118.1) | La recette pnpm laisse hors de l'image servie les dossiers réservés au build, comme npm et Yarn ; elle refusait la clé. Chaque dossier doit exister dans l'arbre construit ; les fichiers exigés et le module lancé sont lus dans l'arbre servi sans eux. Une image statique refuse la clé. |
| pnpm 11.6.0 publié (v2.118.1) | La ligne `node-pnpm-24` (révision `2026.12.03.node.14`, chaîne d'outils v13) publie pnpm 11.6.0. Un arbre qui épingle cette version est servi par elle, et non par la dernière version de sa majeure, dont la révision du verrou reliait des versions déjà tenues à des paquets qui ne les demandaient pas. |
| Provenance des listes hors du contexte de build (v2.118.1) | `app/paas/dependencies.json`, la provenance des listes que la plateforme produit, reste hors du contexte de build de chaque préparation (arbres git, PHP, compositions) : aucun build ne la lit, et un outil du build qui parcourt l'arbre ne la rencontre plus. |
| Tags pnpm gardés pendant une révision (v2.118.1) | La révision d'un verrou pnpm garde à sa version verrouillée chaque dépendance directe déclarée par un tag (`next`, `latest`), puis le verrou reprend le tag de l'arbre : une montée sous pnpm 10 ou 11 ne déplace plus une préversion ni ce qu'elle apporte. |
| Remède d'un refus de révision pnpm (v2.118.1) | Le remède ne propose plus une version que le plan refuserait de déclarer (le verrou de l'arbre la tient déjà) : elle est nommée à part, avec la raison du plan. |
| Refus du détecteur de secrets nommé (v2.118.1) | Un refus du scan par le détecteur de secrets nomme chaque constat dans le message (règle, fichier, ligne, gravité ; jamais la valeur), au lieu de « 0 CRITICAL et 0 HIGH ». |

## 5 septemcenties. v2.118.2 (en production depuis le 2026-12-04)

| Fonction | Ce qui change |
|---|---|
| Tests des apps, corrigé (v2.118.2) | La provenance des listes que la plateforme produit (`paas/dependencies.json`) sort de l'arbre des tests avant leur préparation, comme elle reste hors du contexte du build : une app dont la préparation des tests vérifie tout son arbre (un formateur) ne la rencontre plus. |

## 5 octocenties. v2.118.3 (en production depuis le 2026-12-04)

| Fonction | Ce qui change |
|---|---|
| Cycle de vie npm et Yarn sans service, corrigé (v2.118.3) | Une app npm ou Yarn sans service exécute son cycle de vie et crée ses comptes par le moteur de paas-entry, dès que son cycle de vie déclare une autre clé que `init` (`lifecycle.state_directory`, `lifecycle.http_checks`, `accounts`…) : ces clés étaient refusées comme des clés que la recette n'exécute pas. Un cycle de vie réduit à `init` garde l'entrée technique. |
| `build.node.root` en npm, corrigé (v2.118.3) | Le projet servi d'un build de source npm peut se trouver dans un dossier de l'arbre, à côté des autres projets que le build installe (`build.node.projects`) : son manifeste et son verrou y sont lus, il y est installé et construit, sa production y est installée ; les processus démarrent à la racine de l'arbre. Un arbre sans package.json à sa racine était refusé. |
| `packageManager` npm sans version, corrigé (v2.118.3) | Un `packageManager` qui nomme npm sans version (« npm ») n'épingle aucune version : il se lit comme absent, à côté du verrou de l'arbre. Il était refusé (ENV_NPM_TOOLCHAIN_REQUIRED). |

## 5 novemcenties. v2.118.4 (en production depuis le 2026-12-04)

| Fonction | Ce qui change |
|---|---|
| Mises à jour npm déclarées, corrigé (v2.118.4) | La liste que la plateforme produit pour `build.node.dependency_updates` garde, d'une dépendance qu'elle monte sous le paquet qui la demande, ce que le verrou de l'arbre en écrivait (son `funding`, un avis de dépréciation). Elle était refusée à sa livraison (ENV_NPM_DEPENDENCY_UPDATE_REVISION, « funding changé »). |
| Refus d'une révision du verrou npm, corrigé (v2.118.4) | Le refus d'un champ qu'une révision du verrou ne peut pas changer (ENV_NPM_DEPENDENCY_UPDATE_REVISION) nomme sa valeur dans le verrou de l'arbre et dans la liste produite. Il ne nommait que le champ. |

## 5 decemcenties. v2.119.0 (en production depuis le 2026-12-05)

| Fonction | Ce qui change |
|---|---|
| `build.node.runtime_exclude_paths` sous `node_modules` (v2.119.0) | En npm, Yarn et pnpm, la clé laisse hors de l'image servie un fichier ou le dossier d'un paquet sous `node_modules`, magasin de pnpm compris (`node_modules/.pnpm/@portee+nom@1.0.0/…`) : un outil de build (esbuild, tsc) ne reste plus dans l'image, ni dans son scan ni dans son SBOM. Une seule règle pour les trois : 32 chemins au plus, faits de lettres, de chiffres et de `. _ - @ +` ; jamais tout l'arbre `node_modules`, ni un fichier par lequel le scan compte des paquets (le `package.json` d'un paquet, `.dist-info`, `.egg-info`, `Cargo.lock`, `composer/installed.json`). Yarn et pnpm refusaient tout chemin sous `node_modules`. |
| `build.python.runtime_exclude_paths` (v2.119.0) | La recette Python déclarée laisse hors de l'image servie les chemins de l'app construite qui ne servent qu'au build ou aux tests (les sources Rust d'un module natif déjà compilé, le paquet de test d'une dépendance de l'environnement), une fois toutes les commandes du build passées ; le build propre d'un processus la porte aussi. Sous `.venv`, seulement dans `site-packages` ; jamais un fichier par lequel le scan compte des paquets, ni le code que lance une commande de l'image servie. La recette Python composée (Python et Node) la refuse. |
| Chemin exclu qui passe par un lien, corrigé (v2.119.0) | Un chemin de `build.node.runtime_exclude_paths` qui passe par un lien (le lien `node_modules/<nom>` que pnpm pose vers son magasin) arrête le build et nomme le chemin réel à déclarer (ENV_NODE_LAYOUT_EXCLUDED_LINK) : il était trouvé présent et ne retirait rien. Un chemin qui est lui-même un lien laisse le lien hors de l'image et garde sa cible ; le build le dit. pnpm refuse désormais, comme npm et Yarn, un chemin qui couvre un fichier requis, le module du processus web ou le script de `lifecycle.init` ; npm lit 32 chemins au plus (64 avant). |
| Scan et SBOM d'une image PHP, corrigé (v2.119.0) | Un paquet qu'un `installed.json` de Composer livré dans l'arbre liste sans que l'image tienne son dossier (un paquet de développement, ou retiré d'une bibliothèque embarquée) ne compte plus au scan ni au SBOM. Il comptait, failles comprises, alors que son code était absent de l'image. |
| Paquets système, .NET et Node sur OpenSSL 4.0.4, corrigé (v2.119.0) | La liste `runtime-packages` `2026.12.05.packages.13` donne ffmpeg en 9.1, la 9.0 portant une faille CRITICAL sans correction publiée. Le catalogue .NET `2026.12.05.dotnet.3` et les images d'exécution Node 14.21.3, 16.20.2, 22.23.4 et 24.20.0 (v2) que cette liste nomme sont sur OpenSSL 4.0.4 : leur 4.0.3 était refusé au scan (HIGH) depuis la base du 04/12. Une fiche qui nomme `2026.11.27.dotnet.2` garde l'ancienne image : nommer `2026.12.05.dotnet.3`. |
| Ligne Ruby 4.0 sur OpenSSL 4.0.4, corrigé (v2.119.0) | Le catalogue `2026.12.05.ruby40.3` (même recette `ruby40-bundler-offline-v1`, Ruby 4.0.10) met ses images d'exécution, de compilation et de build sur OpenSSL 4.0.4 : leur 4.0.3 refusait au scan (HIGH) toute app de la ligne depuis la base du 04/12. Le compilateur ne porte plus pnpm (une faille CRITICAL, cross-spawn) : une étape `pnpm` sans `build.toolchains.node` y est refusée au plan (ENV_RUBY_PNPM_WITHOUT_FRONTEND). Une fiche qui nomme une révision antérieure la garde : nommer `2026.12.05.ruby40.3`. |

## 5 undecemcenties. v2.119.1 (en production depuis le 2026-12-05)

| Fonction | Ce qui change |
|---|---|
| Plan d'un arbre PHP livré avec ses bibliothèques, corrigé (v2.119.1) | La 2.119.0 refusait le plan (`build_policy.unresolved_plan`, `unknown_command`) d'un arbre PHP livré avec ses bibliothèques, sans installation Composer au build, quand un `installed.json` y liste des paquets sans leur dossier : la politique de build lisait comme du shell la dernière étape de l'image, celle qui vérifie que ces paquets sont absents. Le plan est admis ; le scan et le SBOM ne comptent toujours pas ces paquets (v2.119.0). |

## 5 duodecemcenties. v2.119.2 (en production depuis le 2026-12-05)

| Fonction | Ce qui change |
|---|---|
| Plusieurs projets Composer dans un arbre (v2.119.2) | `build.php.composer_projects` déclare de 1 à 8 autres projets Composer de l'arbre, chacun avec son `composer.lock` : chacun est installé depuis son verrou dans son propre étage, avec ses montées et ses versions forcées, et sa liste est produite après celle du projet déclaré (`build.php.composer_project`). Jusqu'à la 2.119.1, seul le projet déclaré était installé : le vendor des autres restait livré tel quel, avec ses défauts. L'exigence PHP d'un projet et des manifestes que son greffon de fusion inclut est fusionnée comme le greffon la fusionne. |
| Yarn : une montée que refusait un motif des seuls outils exclus, corrigé (v2.119.2) | En Yarn classique et berry, une montée déclarée (`build.node.dependency_updates`) passe quand un motif de sa ligne que sa plage refuse n'est demandé que par des paquets que l'image laisse dehors (`build.node.runtime_exclude_paths`) : ce motif reste dans sa plage, et la liste à produire le nomme. Jusqu'à la 2.119.1, ce motif refusait la montée. |
| Trois refus Composer qui disent quoi écrire, corrigé (v2.119.2) | Sans `build.php.composer_version`, le refus nomme les versions publiées et la dernière (`ENV_COMPOSER_VERSION_REQUIRED`), au lieu de « non publiée » ; avec `source.root`, un projet déclaré sans `composer.json` dit que son chemin se lit depuis ce dossier ; un vendor livré en conflit est nommé, avec le projet dont il est le `vendor-dir`. |

## 5 tredecemcenties. v2.119.3 (en production depuis le 2026-12-06)

| Fonction | Ce qui change |
|---|---|
| Prisma pour une app Python (v2.119.3) | `build.python.prisma` : Prisma Client Python, à la version de la liste, utilise la CLI Prisma et ses moteurs que la plateforme sert pour cette version (packages.14 : prisma 0.11.0, CLI 5.4.2), copiés au build et dans l'image servie et nommés au client : rien n'est téléchargé. `build.python.build_packages` installe à l'étape de build des paquets système de la liste publiée (`nodejs`), sans réseau. La CLI demande `nodejs` à l'étape de build, `nodejs` et `openssl` dans `runtime.packages`. Jusqu'à la 2.119.2, le client téléchargeait Node et la CLI au premier appel, ce que le build hors réseau refuse. |
| Montées et versions forcées du frontend npm d'une recette PHP (v2.119.3) | Le frontend npm d'une recette PHP (`build.frontend.mode` = `build-node-v1`) lit `build.node.dependency_updates` et `build.node.dependency_overrides` comme la recette npm : la liste produite remplace le verrou de l'arbre dans la copie de build, et les versions forcées sont écrites dans son `package.json`. Jusqu'à la 2.119.2, les deux clés y étaient refusées (`V2_PROJECTION_UNSUPPORTED_KEY`). La référence de `build.frontend.replace` dit qu'un fichier que la copie apporte avec les octets de l'arbre ne s'y déclare pas. |
| Listes Composer de la racine et des autres projets, corrigé (v2.119.3) | Quand le projet déclaré est la racine, à côté d'autres projets (`build.php.composer_projects`), chaque liste à produire est annoncée au chemin de son projet (`paas/dependencies/<projet>/composer.lock`). Jusqu'à la 2.119.2, celle du projet suivant l'était au chemin de la racine, et la livraison de la liste de la racine était refusée (`ENV_DEPENDENCY_DELIVERY_INVALID`). |
| Vendor livré avec ses paquets de développement, corrigé (v2.119.3) | Un vendor livré installé avec ses paquets de développement, déclaré à reconstruire (`composer_rebuild_committed_vendor`), se reconstruit depuis son verrou, sans eux, quand ses paquets de production sont ceux du verrou ; mis à jour en place, il reste refusé. Chaque refus du vendor livré nomme l'inventaire, le verrou et le projet. Jusqu'à la 2.119.2, ce vendor était refusé par son seul code (`ENV_COMPOSER_COMMITTED_VENDOR_DEVELOPMENT`). |
| Révision d'un verrou Composer sans développement, corrigé (v2.119.3) | La révision d'un verrou produit sans paquets de développement ne fusionne plus les `require-dev` des fichiers que le greffon de fusion inclut, et n'ajoute plus leurs paquets. Quand plusieurs paquets apparaissent, son refus dit combien, combien de développement, et les trois premiers. Jusqu'à la 2.119.2, la révision les ajoutait, et son refus ne nommait que le premier. |

## 5 quattuordecemcenties. v2.119.4 (en production depuis le 2026-12-06)

| Fonction | Ce qui change |
|---|---|
| Paquets système d'une recette Python Wolfi, corrigé (v2.119.4) | Les paquets système de `runtime.packages` s'installent de nouveau sans réseau dans l'image servie, et la base de paquets de l'image dit ce qu'elle contient. Le runtime réduit retirait la roue d'amorçage de pip de cette base, mais pas du world ni des dépendances. Depuis la liste des paquets du 05/12 (packages.13), chaque installation était refusée (`masked in: --no-network`), y compris pour une app Prisma (`build.python.prisma` exige `nodejs` et `openssl`) ; avant, elle réinstallait la roue retirée. |

## 5 quindecemcenties. v2.119.5 (en production depuis le 2026-12-07)

| Fonction | Ce qui change |
|---|---|
| Dossier d'un paquet npm livré dans l'arbre, remplacé (v2.119.5) | Un dossier de l'arbre qui est un paquet npm publié, sans verrou qui le nomme (une bibliothèque du navigateur copiée dans un arbre PHP), se remplace par une autre version publiée du même paquet : `source.packages.<chemin>.replaces` nomme la version que porte le dossier. Le plan et la préparation prouvent que le dossier est cette version telle que le registre la publie (par ses chemins, puis par ses objets ; `ENV_SOURCE_PACKAGE_NOT_PUBLISHED` sinon), le laissent hors du contexte de build et placent la version déclarée ; la préparation PHP place désormais les paquets déclarés. Jusqu'à la 2.119.4, aucune clé ne relevait un tel dossier, que le scan refusait. |

## 5 sedecemcenties. v2.120.0 (en production depuis le 2026-12-08)

| Fonction | Ce qui change |
|---|---|
| Bun : chemins réservés au build hors de l'image servie (v2.120.0) | `build.bun.runtime_exclude_paths` laisse hors de l'image servie ce qui ne sert qu'au build (un CLI, ses dépendances), après l'installation sans les dépendances de développement, par la règle de `build.node.runtime_exclude_paths` : 32 chemins de l'arbre au plus, sous `node_modules` un fichier ou le dossier d'un paquet, jamais un fichier par lequel le scan compte des paquets ; ce que lance le processus web reste. |
| Go : l'erreur de `go get` nommée (v2.120.0) | Le refus d'une montée déclarée (`ENV_GO_MODULE_UPDATE_FAILED`) donne l'erreur de `go get`, avec les lignes que Go indente sous elle, et non l'avis qu'il écrit après elle (module déprécié du graphe, version retirée, téléchargement) ; de même à l'acquisition (`ENV_GO_ACQUISITION_FAILED`). |
| PHP, vendor livré sans composer.json : les paquets installés hors du vendor (v2.120.0) | Un paquet que l'inventaire a installé hors du vendor (les ressources npm et bower qu'un greffon place dans `view/asset/`) garde sa place par les greffons déclarés (`build.php.composer_plugins`), le composer.json dérivé portant `extra.installer-paths` ; sans greffon, la mise à jour en place est refusée au plan (`ENV_COMPOSER_INSTALLER_PLUGIN_REQUIRED`). |
| Bun : l'image servie sur OpenSSL 4.0.4 (v2.120.0) | Le catalogue `2026.12.07.bun.4` sert `bun-runtime` 1.4.4-wolfi-v3, OpenSSL 4.0 à 4.0.4-r0 : 0 CRITICAL, 0 HIGH. Une app y passe par son catalogue. |
| pnpm : un verrou reformaté (v2.120.0) | Un verrou qu'un autre outil a reformaté (Prettier : clés entre guillemets doubles, accolades à espaces) se révise comme pnpm l'écrit : la montée d'un paquet à portée s'applique, et les versions que la révision ne touche pas gardent l'entrée de l'arbre. |
| Listes de dépendances : plus de 128 fichiers (v2.120.0) | La demande de production porte autant de fichiers que le plan en lit (`source.limits.input_files`, 1 024 au plus), et son refus nomme la borne franchie, le nombre de fichiers ou leurs octets. |

## 5 septendecemcenties. v2.120.1 (en production depuis le 2026-12-08)

| Fonction | Ce qui change |
|---|---|
| Bun : la révision d'un bun.lock écrit par un autre Bun (v2.120.1) | Les montées et les versions forcées déclarées (`build.bun.dependency_updates`, `build.bun.dependency_overrides`) révisent un `bun.lock` qu'un autre Bun a écrit : la production les place sans monter les paquets partagés, et Bun relit la liste figée sans la récrire. Jusqu'à la v2.120.0, une telle révision était refusée (`ENV_BUN_DEPENDENCY_UPDATE_REVISION`). |
| Chaînes d'outils de build sans les HIGH corrigés en amont (v2.120.1) | Catalogues `2026.12.08.bun.5` (Bun v4, 0 HIGH), `2026.12.08.node.15` et `2026.12.08.node-libraries.10` (Node v14 et v15), `2026.12.08.go.22` (Go v20 et v21) ; restent acceptés, datés, ce que seul tar 8 corrige et les HIGH des pnpm 11.6.0 et 11.10.0 servis exprès. |
| pnpm : une clé d'overrides de l'app jamais écrite deux fois (v2.120.1) | La révision n'écrit pas une seconde fois dans `pnpm-workspace.yaml` une clé d'overrides que l'app déclare, et une version forcée sur une telle clé est refusée en la nommant (`ENV_DEPENDENCY_REQUEST_INVALID`). |
| Go : l'erreur de `go get` entière, et dans l'échec de l'app (v2.120.1) | Le refus d'une montée déclarée (`ENV_GO_MODULE_UPDATE_FAILED`) garde l'erreur de Go jusqu'à 1000 caractères, sans les dossiers du cache de modules : un import trouvé dans deux modules nomme les deux modules et leurs versions. `last_failure` (`paas apps`, `paas apps info`) porte `detail`, le refus dans les mots de l'étape. |
| Scan : le fichier de chaque constat d'un paquet de langage (v2.120.1) | `paas builds cve` nomme, pour chaque constat d'un paquet de langage, le fichier de l'image qui le porte (`pkg_path` ; `path` dans la liste bloquante ; colonne `TARGET` de la CLI), le `package.json` d'un paquet npm : la copie à monter ou à exclure (`build.*.runtime_exclude_paths`) se lit dans le rapport. |

## 5 octodecemcenties. v2.120.2 (en production depuis le 2026-12-08)

| Fonction | Ce qui change |
|---|---|
| pnpm 12 : une révision de montées seules garde ce que rien ne monte (v2.120.2) | Une révision de montées seules garde les arêtes vers un paquet de plusieurs versions du verrou que rien ne monte, et un pair qu'aucun paquet ne fournit suit la montée de l'instance qu'il tenait (rollup `*` d'un plugin : 4.52.4 → 4.59.0). Jusqu'à la v2.120.1, pnpm rebranchait ces paquets sur une autre version du verrou, et la liste était refusée (`ENV_PNPM_DEPENDENCY_UPDATE_REVISION`). |
| Bun : le plan d'une app Bun à 256 Kio (v2.120.2) | Le plan d'une app Bun a 256 Kio, comme celui d'une app pnpm ou Yarn : il voyage toujours compressé et grandit avec la liste que la plateforme produit (`build.bun.dependency_updates`, `build.bun.dependency_overrides`). Jusqu'à la v2.120.1, 64 Kio : un plan de 3 montées et 49 versions forcées (80 390 octets) était refusé (`ENV_PLAN_LIMIT`). |
| L'échec d'une app porte le détail de tout refus (v2.120.2) | `last_failure` (`paas apps`, `paas apps info`) porte `detail` pour tout refus qui a un message : celui du diagnostic d'un plan refusé, sa clé devant, et celui d'un refus que la plateforme reconnaît dans ce qu'une commande a écrit. Jusqu'à la v2.120.1, seul un refus écrit « CODE: détail » par une étape en donnait un. |

## 5 novemdecemcenties. v2.120.3 (en production depuis le 2026-12-09)

| Fonction | Ce qui change |
|---|---|
| Listes de dépendances : autant de sources que la demande (v2.120.3) | La provenance d'une liste produite se relit avec autant de sources que sa demande en porte (`source.limits.input_files`, 1 024 au plus). Jusqu'à la v2.120.2, 128 au plus : la liste d'un espace de travail pnpm de plus de 128 manifestes, produite, était refusée à sa livraison (`ENV_DEPENDENCY_DELIVERY_INVALID`). |
| Yarn classique : le binaire lancé d'une dépendance forcée (v2.120.3) | Le binaire lancé d'une dépendance directe forcée (`build.node.dependency_overrides`) se vérifie sur l'entrée que la liste produite tient pour elle, la version forcée étant sa spécification dans la copie de build. Jusqu'à la v2.120.2, le plan était refusé (`ENV_NODE_BASE_PARAMETERS_INVALID`). |
| Yarn classique : un paquet remplacé par un autre nom (v2.120.3) | `build.node.dependency_overrides` admet `nom=cible@X.Y.Z`, comme en Yarn berry : la résolution `npm:cible@X.Y.Z`, et la spécification d'une dépendance directe ; chaque motif du paquet remplacé à la version de la cible, depuis son archive. Jusqu'à la v2.120.2, refusé (`ENV_YARN_DEPENDENCY_OVERRIDE_ALIAS_UNSUPPORTED`). |
| Bun : une montée par ligne de version (v2.120.3) | `build.bun.dependency_updates` : deux montées d'un même paquet élèvent chacune les instances de sa ligne (sa majeure, ou `0.y`), un paquet que le verrou tient en plusieurs lignes ; une seule élève toutes les instances sous elle, comme avant. |
| Catalogue Go go.23 (v2.120.3) | Les chaînes d'outils de build de go.22, leurs failles acceptées reconduites au 08/01/2027 (ce que seul tar 8 corrige, et les pnpm servis exprès), avec deux de tar 7.5.24 relevées le 08/12. |

## 5 viginticenties. v2.120.4 (en production depuis le 2026-12-09)

| Fonction | Ce qui change |
|---|---|
| pnpm : un paquet que le catalogue fixe (v2.120.4) | Un paquet que les overrides de l'app fixent par le catalogue de pnpm-workspace.yaml (`catalog:`) se monte par l'entrée de ce catalogue (un correctif de l'arbre) : la liste produite l'enregistre, chaque instance passe à cette version, et le plan la montre avec les versions forcées ; le refus nomme chaque override qui diffère. Jusqu'à la v2.120.3, refusé à la production de la liste (`ENV_PNPM_DEPENDENCY_UPDATE_REVISION`). |
| Journal de build hors UTF-8 (v2.120.4) | Un journal de build qui n'est pas de l'UTF-8 valide (sa queue coupée dans un caractère) est enregistré, décodé avec perte. Jusqu'à la v2.120.3, le plan de contrôle le refusait, et le build, son image poussée, était marqué en échec. |
| Bun : 128 versions forcées (v2.120.4) | `build.bun.dependency_overrides` admet 128 versions forcées (64 jusqu'à la v2.120.3) : la famille d'un framework et les autres versions forcées d'une app y tiennent. |
| Catalogue PHP php.37 (v2.120.4) | Les 17 recettes de php.36, avec sqlite-libs 3.54.1-r0 là où l'image le porte (trois failles HIGH sur 3.53.4-r0), xz-libs, libffi et imagemagick à jour ; PHP, ses extensions et la configuration inchangés. |
| SBOM : le dossier qu'un paquet placé remplace (v2.120.4) | D'une app PHP, le paquet Composer qu'un `installed.json` de l'arbre installe au dossier qu'un paquet placé remplace (`source.packages.<chemin>.replaces`) ne figure plus au SBOM : seul le paquet placé y nomme le dossier. |

## 5 viginticenties. v2.120.5 (en production depuis le 2026-12-09)

| Fonction | Ce qui change |
|---|---|
| pnpm 12 : une version forcée et ses pairs (v2.120.5) | Une version forcée (`build.node.dependency_overrides`) passe aussi aux instances que le verrou tient comme pair (un pair facultatif qu'aucun parent ne fournit, que pnpm résout depuis le graphe), quand leur plage l'admet : l'override de pnpm ne touche jamais un pair. Jusqu'à la v2.120.4, la révision laissait ce pair à son ancienne version, et le plan refusait la liste (`ENV_PNPM_DEPENDENCY_OVERRIDE_REVISION`). |
| Bun : 1 024 paquets ajoutés, plages nommées d'un coup (v2.120.5) | Une révision Bun ajoute 1 024 paquets au plus (512 jusqu'à la v2.120.4) ; le refus d'une dépendance hors de sa plage (`ENV_BUN_DEPENDENCY_UPDATE_DEPENDENCY`) nomme d'un coup toutes celles des entrées placées (8 au plus), chacune avec l'override ou la version forcée de l'app qui la fixe. |
| Catalogues Node 24.22.3 Debian 12 (v2.120.5) | node.16, node-yarn.6 et node-npm.8 servent l'image d'exécution v3 : glibc 2.36-9+deb12u15 du dépôt de sécurité Debian (libc6 2.36-9+deb12u14 : CVE-2026-136270, HIGH) ; recettes et chaînes d'outils inchangées. |
| Catalogue node-yarn-libraries.3 (v2.120.5) | L'image d'exécution Wolfi Node 24.22.3 v2, OpenSSL 4.0 en 4.0.4-r0 (deux failles HIGH sur 4.0.3-r8), celle de node-libraries.9 et .10 ; recette et chaîne d'outils inchangées. |
| SBOM : un vendor refait au build (v2.120.5) | D'une app PHP au vendor commité que le build refait (`composer-install-lock-v1`), le paquet Composer que son `installed.json` installe au dossier d'un paquet placé quitte aussi le SBOM : la préparation lit ce fichier là où elle remet le vendor refait. |

## 5 viginticenties. v2.120.6 (en production depuis le 2026-12-10)

| Fonction | Ce qui change |
|---|---|
| Composer : remplacer un dossier du vendor installé (v2.120.6) | `build.php.composer_replacements` (8 au plus) remplace, après l'installation Composer, un dossier du vendor par un paquet npm publié, quand un paquet Composer livre une copie vulnérable d'une bibliothèque que son amont ne monte pas : l'archive du registre npm vérifiée par son empreinte d'intégrité, les chemins gardés remis en place, le reçu dans l'image (`/opt/paas-dependencies/composer.replaced.json`). |
| PHP : des fichiers ajoutés à l'arbre servi (v2.120.6) | `build.php.files` (avec `composer-install-lock-v1`) pose dans l'arbre servi jusqu'à 8 fichiers que l'arbre n'a pas (texte statique, 4 096 octets au plus) : le réglage qu'exige une version forcée ou remplacée, une clé de licence open source par exemple. Écrits dans l'étape Composer, copiés dans l'image ; jamais de secret. |
| Bundler : une version forcée au-delà d'une plage (v2.120.6) | `build.ruby.dependency_overrides` (`nom@X.Y.Z`, 16 au plus) force une gem au-delà de la plage qu'une autre gem du verrou lui donne : le verrou, la gemspec de cette gem et le Gemfile racine sont révisés ensemble, et l'installation figée les accepte. |
| Catalogues Node : chaînes d'outils refaites (v2.120.6) | node.17, node-libraries.11, node-yarn.7, node-yarn-libraries.4 et node-npm.9 servent les chaînes d'outils pnpm v16 et v17, Yarn v11 et v12 et Yarn berry v12, refaites pour les HIGH corrigés en amont (OpenSSL 4.0.4-r0 ; node-gyp, npm et leurs copies à jour). |
| Plan de contrôle : base Ubuntu 24.04 v2 (v2.120.6) | L'image du plan de contrôle repose sur la base v2, aux archives signées du 09/12 (glibc 2.39-0ubuntu8.13), dont la définition est versionnée au dépôt. |

## 5 viginticenties. v2.120.7 (en production depuis le 2026-12-11)

| Fonction | Ce qui change |
|---|---|
| Composer : un remplacement du vendor sous overlayfs (v2.120.7) | Le remplacement d'un dossier du vendor (`build.php.composer_replacements`) copie ses chemins gardés au lieu de les renommer : il passe quand ce dossier vient d'une couche inférieure de l'image. Jusqu'à la v2.120.6, l'étape s'arrêtait (`ENV_COMPOSER_REPLACEMENT_IO`). |
| Bun : une liste qui se relit en verrou figé (v2.120.7) | La révision d'une liste Bun (`build.bun.dependency_updates`, `build.bun.dependency_overrides`) retire les entrées qu'elle rend orphelines, comme la lecture de Bun les nettoie ; 2 048 paquets ajoutés au plus. Jusqu'à la v2.120.6, Bun refusait en verrou figé une liste produite qui les gardait. |
| Bun : une version forcée hors d'une plage placée (v2.120.7) | Le contrôle du plan admet une dépendance qu'une version forcée tient hors de la plage d'une entrée placée, et un paquet déclaré que la révision rend orphelin ; chacun est nommé dans le plan. Jusqu'à la v2.120.6, ces deux cas étaient refusés. |
| Bun : des montées jugées par les entrées qui restent (v2.120.7) | Une montée n'est jugée que par les entrées qui restent dans la liste, et la liste produite par toutes celles qu'elle garde ; la révision retire ce qu'elle a placé sous une entrée devenue orpheline, et replace une dépendance qu'un placement masquait. |
| Entrée : une app que l'entrée n'atteint plus (v2.120.7) | Une app en service que l'entrée n'atteint plus (son Service ou son alias absent ou faux, la page 503) est signalée par la plateforme et raccordée par l'exploitant, sans déploiement. Rien à déclarer dans paas.xml. |

## 5 viginticenties. v2.120.8 (en production depuis le 2026-12-12)

| Fonction | Ce qui change |
|---|---|
| PHP : le catalogue php.38 (v2.120.8) | Les dix-sept images PHP de `2026.12.12.php.38` sont refaites avec apache2 2.4.72, apk-tools 3.0.12 et imagemagick 7.1.2.37 : aucune vulnérabilité au scan. Déclarer `<catalogue>2026.12.12.php.38</catalogue>`. Jusqu'à la v2.120.7, php.37 portait apache2 2.4.71, que le scan bloquait. |
| pnpm : des correctifs de source déclarés (v2.120.8) | La forme complète de `patches` (un diff unifié d'un fichier de l'arbre, `sha256_before`, `sha256_after`, `source_sha256` en option) s'applique au build de la recette pnpm, avant l'installation ; les tests lisent alors l'image (`build.test.tree` = `built`). Refus nommés `ENV_SOURCE_PATCH_*`. Jusqu'à la v2.120.7, aucune recette n'exécutait cette clé. |
| `paas run` en échec (v2.120.8) | Un job `paas run` qui échoue ne met plus l'app en erreur. Rien à déclarer dans paas.xml. |
| Secrets : une valeur scellée après une valeur tirée (v2.120.8) | Une valeur scellée remplace la valeur que la plateforme avait tirée sous le même nom ; une valeur posée par le tenant reste (`V2_SECRET_SEALED_HELD`). Jusqu'à la v2.120.7, ce passage était refusé sur une app en service. |
| `paas run -- CMD` dans l'environnement de l'app (v2.120.8) | Sur une image construite par la v2.120.8 ou après, la commande voit les variables, relais et certificats des services du paas.xml, sans les étapes du cycle de vie ; sur une image plus ancienne, la réponse le dit, et `paas builds rebuild` la refait. |
| Entrée : l'alerte d'une app non servie (v2.120.8) | L'alerte d'une app que l'entrée n'atteint plus nomme de nouveau l'état de son Service. Rien à déclarer dans paas.xml. |

## 5 viginticenties. v2.120.9 (en production depuis le 2026-12-13)

| Fonction | Ce qui change |
|---|---|
| `paas run` sur une image construite il y a plus de 24 h (v2.120.9) | `paas run` et les jobs déclarés admettent l'image servie par le plan gelé de son propre build, le scan vérifié au build : un run passe sur une image de plus de 24 h, ou dont la recette a changé depuis son build. Rien à déclarer dans paas.xml. Jusqu'à la v2.120.8, le run était refusé (`admission_no_admissible_build`), et `paas builds rebuild` ne le rétablissait que pour 24 h. |
| `paas builds rebuild` : « ready » à la fin de la fenêtre (v2.120.9) | Le suivi d'un déploiement reste à `deploying` jusqu'au verdict de la fenêtre de stabilité de la release (ready, crashloop, failed). Rien à déclarer dans paas.xml. Jusqu'à la v2.120.8, « ready » était annoncé à l'ouverture de la fenêtre, avant tout pod prêt de la release. |

## 5 viginticenties. v2.120.10 (en production depuis le 2026-12-13)

| Fonction | Ce qui change |
|---|---|
| `paas run -- CMD` dans l'environnement d'une app PHP, Python ou Ruby (v2.120.10) | Sur une image que démarre l'entrée PHP, Python ou Ruby et construite par la v2.120.10 ou après, la commande passe par le mode one-off de cette entrée : elle voit les variables, relais et certificats des services du paas.xml, sans les étapes du cycle de vie ni le serveur. Sur une image plus ancienne, la réponse le dit, et `paas builds rebuild` la refait. Rien à déclarer dans paas.xml. |

## 5 viginticenties. v2.120.11 (en production depuis le 2026-12-13)

| Fonction | Ce qui change |
|---|---|
| `patches` appliqué par la recette Bun (v2.120.11) | Une app Bun peut déclarer des correctifs de son code (`<patches>`, forme complète : le diff unifié d'un fichier de l'arbre, ses empreintes avant et après) : la plateforme les vérifie au plan, les applique une fois au build, dans un étage d'où `bun-build` copie l'arbre, et les tests lisent l'image construite (`build.test.tree` = `built`) ; l'image porte l'étiquette `paas.io.source-patches`. Jusqu'à la v2.120.10, une app Bun qui en déclarait était refusée. Les plans Bun faits par la v2.120.11 ont une nouvelle empreinte. |

## 5 viginticenties. v2.120.12 (en production depuis le 2026-12-14)

| Fonction | Ce qui change |
|---|---|
| Catalogue Bun `2026.12.13.bun.6` sur Node 26.15.0 (v2.120.12) | Même recette `bun-1.4.4-v1` ; les images d'exécution et de build passent à Node 26.15.0 : le 13/12, Wolfi ne servait la correction de quatre failles HIGH de Node 24.22.3 que dans Node 26, et ces failles arrêtaient au scan toute app Bun. Une app y passe par sa ligne `<catalogue>`. |
| Lignes Node 24 et frontaux Go sur Node 24.24.0 (v2.120.12) | `2026.12.13.node.18`, `node-yarn.8`, `node-npm.10`, `node-libraries.12` et `node-yarn-libraries.5` servent et construisent sur Node 24.24.0, la publication de sécurité Node du 07/12 ; `go.24` y construit et teste les frontaux des apps Go. Leurs recettes sont nommées en 24.24.0 (`node-24.24.0-…`). Une app y passe par ses lignes `<runtime_version>`, `<recipe>`, `<catalogue>` (et la version de `build.node` si elle l'épingle). |
| `build.env` lu par la recette Bun (v2.120.12) | Les variables du build d'une app Bun (par exemple `VITE_ADMIN_API_HOST=auto`) et l'adresse de l'app (`{{app.public_url}}`, `{{app.host}}`, avec les tests sur l'arbre construit) sont posées après l'installation hors réseau et avant `build.bun.build_script`, comme pour une app Node servie. Jusqu'à la v2.120.11, une app Bun qui en déclarait était refusée. |

## 5 viginticenties. v2.120.13 (en production depuis le 2026-12-14)

| Fonction | Ce qui change |
|---|---|
| Catalogue .NET `2026.12.14.dotnet.4` (v2.120.13) | Recette `dotnet-10.0.116-v1` : ASP.NET Core 10.0.16 et SDK 10.0.116, pris aux archives officielles de Microsoft, images à 0 CRITICAL et 0 HIGH ; l'outil `dotnet-user-jwts`, qui portait Microsoft.Bcl.Cryptography 10.0.2, reste hors de l'image du SDK. Une app y passe par ses lignes `<recipe>` et `<catalogue>`. |
| Python : paquet laissé orphelin par une montée (v2.120.13) | Sur une liste exacte, `build.python.dependency_updates` retire de la liste produite ce que la montée laisse exigé par rien, nommé dans le plan ; jamais un paquet que le projet exige lui-même ; un registre qui ne répond pas laisse la liste entière. |
| Python : version forcée sur une liste exacte (v2.120.13) | Au plan et à la production de la liste, `build.python.dependency_overrides` s'applique aussi à `uv.lock`, `poetry.lock`, `Pipfile.lock` et aux requirements à versions exactes : la plage de tout paquet qui exige le paquet forcé, et celle de l'app, sont passées outre et nommées dans la liste produite (`# plage passée outre : …`) et dans le plan ; toute autre exigence non tenue est refusée, nommée ; un paquet forcé que la liste n'a pas s'y ajoute si un de ses paquets l'exige. À la v2.120.13, le build vérifie encore la liste installée par `pip check`, qui refuse la plage passée outre d'un paquet installé : une telle app ne se construit qu'à partir de la v2.120.14. |

## 5 viginticenties. v2.120.14 (en production depuis le 2026-12-15)

| Fonction | Ce qui change |
|---|---|
| `build.secrets` lu par la recette .NET (v2.120.14) | Chaque secret déclaré de l'app est monté sous son nom sur les étapes qui lancent MSBuild (restauration, build, publication, cible), jamais dans une couche ni dans le plan ; MSBuild le lit comme une propriété : `SIXLABORSLICENSEKEY` est `$(SixLaborsLicenseKey)`, la clé de licence qu'exige ImageSharp 3.2 au build Release. Les tests tournent sur l'arbre construit (`build.test.tree` = `built`). Jusqu'à la v2.120.13, refusé. |
| Python : version forcée sur une liste exacte, jusqu'au build (v2.120.14) | Le `pip check` de l'installation n'accepte que les plages que la liste produite nomme passées outre (paquet, version, paquet forcé), chacune écrite au journal du build ; toute autre incohérence reste refusée. Une app qui force ainsi une version sur `uv.lock` ou `poetry.lock` se construit désormais. |
| Catalogue Ruby 4.0 `2026.12.14.ruby40.4` (v2.120.14) | Même recette `ruby40-bundler-offline-v1`, même Ruby 4.0.10 ; l'image d'exécution v5 porte procps 4.0.8 : `ps -o rss= -p PID` répond (le `ps` de BusyBox n'a pas `-p`). Images à 0 CRITICAL et 0 HIGH. Une app y passe par sa ligne `<catalogue>`. |

## 5 unviginticenties. v2.121.0 (en production depuis le 2026-12-16)

| Fonction | Ce qui change |
|---|---|
| Rust : monter une crate du verrou, `build.rust.dependency_updates` (v2.121.0) | Chaque entrée `nom@X.Y.Z` (64 au plus) monte une crate du `Cargo.lock` dans la ligne que Cargo tient pour compatible. L'arbre de l'app ne change pas : la plateforme l'applique à la copie de build du verrou, et le reçu du build liste chaque changement. Refus nommés : `ENV_RUST_DEPENDENCY_UPDATE_INVALID`, `ENV_RUST_DEPENDENCY_UPDATE_UNMATCHED`, `ENV_RUST_DEPENDENCY_UPDATE_REFUSED`. |
| pnpm : une version forcée prend la place des `overrides` de l'app (v2.121.0) | `build.node.dependency_overrides` remplace, dans la copie de build, les `overrides` de l'app qui visent ce paquet, par nom, par plage ou par parent ; le plan les cite. Jusqu'à la v2.120.14, refusé. Limitée à un parent (`parent>nom@X.Y.Z`), elle le reste. |
| Rust : le scan lit les crates des binaires servis (v2.121.0) | Les binaires portent la liste des crates liées (`cargo auditable`) ; le scan et le SBOM la lisent. Jusque-là, aucune crate n'était nommée. Une app y passe par sa ligne `<catalogue>` : `2026.12.16.rust.4`. |
| Rust : image d'exécution avec OpenSSL 4.0.4 (v2.121.0) | Le catalogue `2026.12.16.rust.4` sert une image d'exécution à 0 CRITICAL et 0 HIGH ; la précédente portait 4 HIGH d'OpenSSL 4.0.3, qui refusaient au scan toute app Rust reconstruite. Même recette, même Rust 1.99.1. |
| Go 1.27.5, catalogue `2026.12.15.go.25` (v2.121.0) | La publication de sécurité du 08/12 : six CVE de la bibliothèque standard, que tout binaire embarque. Recettes `go-1.27.5-*`, mêmes images d'exécution. Une app y passe par ses lignes `<recipe>`, `<runtime_version>` et `<catalogue>`. |

## 5 unviginticenties. v2.121.1 (en production depuis le 2026-12-16)

| Fonction | Ce qui change |
|---|---|
| Yarn classique : `build.node.workspaces` pour une app servie ou un site publié (v2.121.1) | 1 à 32 membres, comme le `package.json` de la racine les écrit, installés avec l'app depuis son seul `yarn.lock`. Jusqu'à la v2.121.0, réservé au frontal d'une app Go : `ENV_YARN_WORKSPACES_UNSUPPORTED`. |
| npm : un plan de 256 Kio (v2.121.1) | Comme en pnpm, Yarn et Bun. Jusqu'à la v2.121.0, 128 Kio avec `assets` ou `install_scripts`, 64 sans : une app de 709 paquets était refusée (`ENV_PLAN_LIMIT`). |
| npm : une version forcée atteint ce que demande un autre paquet monté ou forcé (v2.121.1) | `build.node.dependency_overrides` tient partout, quelle que soit la plage demandée : avec sqlite3 6, node-gyp 12 et tar 8.1.9 forcés, la liste gardait un tar 7.5.24 sous chacun des deux premiers. Limitée à un parent lui-même monté ou forcé (`parent>nom@X.Y.Z`), elle est admise. |
| Python : les extras d'un `requirements.txt` à versions exactes (v2.121.1) | `django-allauth[mfa]==65.19.4` : ce que l'extra exige entre dans la liste que la plateforme résout pour une montée ou une version forcée. Jusqu'à la v2.121.0, ces paquets manquaient à l'app. |
| Python : la liste d'une app dont un paquet n'est publié qu'en source (v2.121.1) | Ce que ce paquet demande est lu dans son archive, vérifiée par l'empreinte du registre, quand elle le déclare elle-même ; sa construction n'est plus lancée pour produire la liste. Jusqu'à la v2.121.0, borgbackup 1.4.5, dont la construction cherche des en-têtes, empêchait toute montée et toute version forcée (`ENV_DEPENDENCY_RESOLUTION_FAILED`). |
| Python : extensions C publiées en source seulement (v2.121.1) | Cython 3.3.2 et pkgconfig 1.6.0 sont parmi les outils publiés ; `acl-dev`, `lz4-dev` et `xxhash-dev` s'ouvrent à `build.python.build_packages` par le catalogue `2026.12.16.packages.17`, qui met aussi à jour 12 paquets système. borgbackup 1.4.5 se construit ainsi. |
| Catalogue Rust `2026.12.16.rust.4` (v2.121.1) | L'image qui prépare les sources est la même que celle qui construit, à 0 CRITICAL et 0 HIGH. Publié le 16/12. |

## 5 duoviginticenties. v2.122.0 (en production depuis le 2026-12-17)

| Fonction | Ce qui change |
|---|---|
| Un nouveau compte confirme son adresse (v2.122.0) | Un compte créé à partir de cette version se connecte et lit ; il crée des apps et des services une fois l'adresse confirmée par le lien reçu. D'ici là, toute création répond 403 `email_not_verified`. Un autre message se demande par `POST /v1/auth/resend-verification`. Les comptes d'avant ne changent pas. |
| Suspendre un compte le ferme (v2.122.0, opérateurs) | `paasops lifecycle suspend <tenant> --reason` : connexion, sessions, clés, Git et constructions refusés (403 `account_suspended`) ; apps, tâches planifiées et exécutions arrêtées en 30 secondes ; utilisateur Keycloak désactivé. `unsuspend` rend tout comme avant. |
| Confirmer une adresse à la main (v2.122.0, opérateurs) | `paasops lifecycle confirm-address <tenant> --reason`, quand le message n'est pas arrivé ; tracé dans l'audit. |
| Essais limités (v2.122.0) | 10 mots de passe faux en 15 minutes pour un compte, 50 essais depuis une adresse ; inscriptions : 5 par heure et par adresse, 30 en tout. Au-delà, 429 avec `Retry-After`. Une adresse d'où le compte s'est déjà connecté garde son propre décompte. |
| Sécurité : la connexion par Keycloak (v2.122.0) | `paas login --web` n'ouvre que le compte relié à cet utilisateur Keycloak, jamais celui qui a la même adresse, et n'en crée plus. Sans compte relié : 403 `account_not_linked`. Les comptes existants ont été reliés au premier démarrage. |
| Sécurité : chaque jeton a son usage (v2.122.0) | Un jeton de renouvellement n'ouvre plus l'API, un jeton d'accès ne renouvelle plus une session (401 `token_wrong_use`). Si la base de données ne répond pas, l'accès est refusé (503). |
| Sécurité : ce qui n'est plus sur un nom public (v2.122.0) | L'administration de Keycloak, les jetons du realm des opérateurs et les routes internes de l'API répondent 404 ; depuis la v2.122.1, les jetons des opérateurs se demandent sur leur seul site. |
| Console : les clés des réglages (v2.122.0) | Une clé créée dans la page des réglages fonctionne, et la révoquer l'arrête. Jusqu'à la v2.121.1, cette page rendait une clé sans effet. |
| Quota gratuit dépassé (v2.122.0) | Toutes les apps du compte et leurs tâches planifiées sont mises en pause, puis rendues. Une partie des apps et toutes les tâches planifiées y échappaient. |

## 5 duoviginticenties. v2.122.1 (en production depuis le 2026-12-17)

| Fonction | Ce qui change |
|---|---|
| La page des opérateurs (v2.122.1, opérateurs) | Elle se connecte de nouveau (la v2.122.0 fermait l'adresse dont elle a besoin), par la page de Keycloak. Se déconnecter ferme aussi la session de Keycloak ; un mot de passe se change sur cette page. Le realm des opérateurs refuse un mot de passe envoyé directement. |
| `paasops auth login` (v2.122.1, opérateurs) | Affiche une adresse et un code à confirmer dans un navigateur : aucun mot de passe n'est tapé dans un terminal. Une session finie est dite en une phrase. |
| Supprimer un compte l'efface (v2.122.1, opérateurs) | `paasops lifecycle delete <tenant> --reason … --category … --approver … --days 7 --confirm <tenant>` : le compte ferme aussitôt, se rend pendant le délai (`cancel-deletion`, 1 à 30 jours), puis ses apps, bases, dépôts, images, clés et son utilisateur Keycloak sont effacés. Factures, consommation et audit restent. `lifecycle deletions` dit où chacune en est. Sans délai, il faut deux opérateurs. |
| Un compte suspendu n'a plus rien qui tourne (v2.122.1) | Ses bases et ses autres services s'arrêtent avec ses apps, données gardées, et repartent quand il est rendu. |
| Les limites d'une clé (v2.122.1) | `POST /v1/tenant/api_keys` avec `scopes` : `read`, `deploy`, `write` ou `*`, seul ou sur une app (`app:<id>:deploy`). Ce que la limite ne dit pas répond 403 `key_limit` ; la valeur d'un secret demande `write`. Seule `*` touche au compte lui-même : une clé limitée ne crée pas de clé. Jusque-là, la limite était gardée et jamais lue. |
| Compte dont l'adresse n'est pas confirmée (v2.122.1) | Il ne crée pas non plus de clé, ni de l'API ni SSH. |
| Mots de passe faux (v2.122.1) | Comptés sur tous les realms servis à côté de celui des comptes. |

## 6. Prévu

Chaque capacité est développée comme une option générique : aucune app n'est codée dans la plateforme, l'app
qui en a besoin la déclare dans son `paas.xml`. L'ordre suit la feuille de route ; il peut changer.

| Identifiant | Contenu |
|---|---|
| EX-02, T-05.4 | Modules natifs Node (liaisons précompilées publiées, ou compilation en bac à sable hors réseau) et correctifs `patch-package` de l'amont appliqués hors réseau : Wiki.js (extract-files), cusdis (moteurs Prisma) ; ressources déclarées et scripts d'installation en npm et Yarn. Disponibles depuis v2.72.0 : ressources déclarées servies hors réseau en pnpm et PHP, scripts d'installation déclarés en pnpm, refus au plan des paquets au binaire posé par leur script (section 5 novodecies) |
| N0.NET | Liens déclarés entre apps : disponibles depuis v2.30.0 (section 5 ter). Règles de sortie : prévues. IPv6 : les pods et les Services des apps sont en IPv4 seule depuis v2.105.0 (décision du 2026-11-21) |
| N2.BRUBY, N2.BPY | Combinaisons runtime × service manquantes (Ruby avec MySQL ou MariaDB). Disponibles depuis v2.62.0 : Python avec MySQL (section 5 septdecies) ; depuis v2.52.0 (section 5 nonies) : PHP avec PostgreSQL et Redis, Node et Go avec Redis et MariaDB, plusieurs services par app (N2.BPHP, N2.BNG, N2.MULTI) |
| N2.PGEXT, N2.OPTIONS | PostgreSQL 17 ; réplicas, sauvegarde et PITR. Disponibles depuis v2.52.0 : les extensions de l'image publiée, les bases nommées et le droit de créer des bases ; PostGIS depuis v2.59.0 |
| N0.PROC | Job (commande ponctuelle) ; processus séparés à côté d'un cycle de vie. Disponibles depuis v2.56.0 : worker, cron et release séparés en Node, PHP et Go (section 4) |
| N2.OPENSEARCH, N2.RABBITMQ, N2.S3, N2.CLICKHOUSE, N2.VALKEY | ClickHouse, Valkey, memcached, InfluxDB 2 ; Meilisearch, OpenSearch, RabbitMQ, S3 et LDAP en Ruby. Disponibles depuis v2.58.1 et v2.60.0 en Node et Go, depuis v2.61.0 en PHP, depuis v2.62.0 en Python : Meilisearch, OpenSearch, RabbitMQ, S3, LDAP |
| N0.RUNTIME, N0.EDGE, N0.BUILD, N1.MULTIRT, N1.STATIC | Paquets système, autres réglages d'entrée par app, secrets de build, statique prouvé. Disponibles depuis v2.56.0 : mot de passe de bordure, frontal npm dans les recettes PHP et Ruby |
| N1.JVM, N1.ELIXIR, N1.RUST, N1.DOTNET, N1.VERSIONS | Nouveaux runtimes et versions |
| N1.COMPOSE | Disponible depuis v2.79.3 (section 5 quatertricies) : une image par processus (`processes[].build`) ; le Dockerfile de l'app est disponible depuis v2.34.0, hors de la racine depuis v2.56.0 |
| N2.SMTP, N2.IMAP, N0.TCP, N0.DOMAINS | Domaines d'expédition propres à l'app. Disponibles : ports TCP (v2.74.30), courrier réel, boîte IMAP, courrier entrant et IMAP/POP partagés (v2.78.1 à v2.78.5), domaines vérifiés de l'app |
| N0.GPU, N2.INFERENCE, N0.STORAGE | Nœuds GPU, quotas de GPU. Disponibles depuis v2.79.1 à v2.79.5 : `resources.gpu`, modèles dans l'image, inférence privée |
| N0.SCALE, N0.DEPLOY | Réplicas, autoscaling, placement ; stratégies de déploiement |
