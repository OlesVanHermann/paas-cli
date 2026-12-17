# Version

La version publiée porte un tag Git `vX.Y.Z`. `paas-apps --version` donne la
version installée.

## v2.122.1 — 2026-12-17

- **CLI `paas-apps` 2.122.1**, vérifiée contre l’API client **2.122.1** : le contrat public a 444
  opérations. `get_oauth_url` et `oauth_callback` en sortent : le serveur ne les sert plus, et la connexion par le
  navigateur (`paas-apps login --web`) ne s'en servait pas. `login` et `signup` déclarent leur réponse 429.
- **Documentation du `paas.xml`** à jour de la plateforme 2.122.1 : aucune clé du fichier ne change. Ce que l'API répond de nouveau : 403 email_not_verified à la première création d'un compte neuf dont l'adresse n'est pas confirmée ; 403 key_limit quand une clé créée avec une limite (scopes : read, deploy, write ou *, seule ou sur une app) ne couvre pas la demande ; 403 account_suspended pour un compte fermé ; 429 avec le délai après trop d'essais de connexion ou d'inscriptions. La connexion par le navigateur (paas-apps login --web) ouvre le compte relié à cette identité, et lui seul.

## v2.121.1 — 2026-12-16

- **CLI `paas-apps` 2.121.1**, vérifiée contre l’API client **2.121.1** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.121.1 : deux fonctions : une crate du Cargo.lock se monte par une option (build.rust.dependency_updates) ; en pnpm, une version forcée prend la place des overrides de l'app ; neuf corrections : le scan lit les crates des binaires Rust ; l'image d'exécution Rust passe à OpenSSL 4.0.4 (catalogue rust.4) ; Go 1.27.5 (catalogue go.25) ; les espaces de travail de Yarn classique, pour une app servie ou un site publié ; un plan npm de 256 Kio ; une version npm forcée tenue aussi sous un autre paquet forcé ; les extras d'un requirements.txt à versions exactes ; la liste d'une app dont un paquet Python n'est publié qu'en source, produite sans lancer la construction de ce paquet ; Cython 3, pkgconfig et les en-têtes acl, lz4 et xxhash pour le construire (catalogue packages.17).

## v2.120.14 — 2026-12-15

- **CLI `paas-apps` 2.120.14**, vérifiée contre l’API client **2.120.14** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.14 : cinq corrections : une app Python à versions exactes (uv.lock, poetry.lock) peut forcer une version au-delà des plages déclarées, nommées au plan et au journal du build ; une montée déclarée retire le paquet qu'elle laisse sans usage ; la recette .NET lit les secrets de build (build.secrets), jamais gardés dans l'image ; le catalogue .NET dotnet.4 passe à ASP.NET Core 10.0.16 et au SDK 10.0.116 ; le catalogue Ruby 4.0 ruby40.4 porte la commande ps complète.

## v2.120.12 — 2026-12-14

- **CLI `paas-apps` 2.120.12**, vérifiée contre l’API client **2.120.12** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.12 : quatre corrections : une app Bun peut déclarer des correctifs de son code (patches, vérifiés au plan, appliqués une fois au build) et des variables de build (build.env, l'adresse de l'app comprise) ; le catalogue Bun bun.6 sert et construit sur Node 26.15.0 ; les lignes Node 24 et les frontaux des apps Go passent à Node 24.24.0.

## v2.120.10 — 2026-12-13

- **CLI `paas-apps` 2.120.10**, vérifiée contre l’API client **2.120.10** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.10 : une correction : sur une image que démarre l'entrée PHP, Python ou Ruby, paas run -- CMD passe par le mode one-off de cette entrée et voit les variables, relais et certificats des services, sans les étapes du cycle de vie ni le serveur.

## v2.120.9 — 2026-12-13

- **CLI `paas-apps` 2.120.9**, vérifiée contre l’API client **2.120.9** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.9 : deux corrections : paas run et les jobs déclarés passent sur une image construite il y a plus de 24 h, ou dont la recette a changé depuis son build ; le suivi d'un déploiement reste à deploying jusqu'au verdict de la fenêtre de stabilité de la release, au lieu d'annoncer ready à son ouverture.

## v2.120.8 — 2026-12-12

- **CLI `paas-apps` 2.120.8**, vérifiée contre l’API client **2.120.8** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.8 : six corrections : le catalogue PHP php.38 sans vulnérabilité ; en pnpm, des correctifs de source déclarés (la forme complète de patches), appliqués au build ; un job paas run en échec qui ne met plus l'app en erreur ; une valeur scellée qui remplace une valeur tirée ; paas run -- CMD dans l'environnement de l'app ; l'alerte d'une app que l'entrée n'atteint plus, qui nomme de nouveau l'état de son Service.

## v2.120.7 — 2026-12-11

- **CLI `paas-apps` 2.120.7**, vérifiée contre l’API client **2.120.7** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.7 : cinq corrections : en Composer, un remplacement du vendor qui passe quand le dossier vient d'une couche inférieure de l'image ; en Bun, une liste produite qui se relit en verrou figé, une version forcée admise hors de la plage d'une entrée placée, des montées jugées par les entrées qui restent ; une app que l'entrée n'atteint plus, signalée et raccordée sans déploiement.

## v2.120.6 — 2026-12-10

- **CLI `paas-apps` 2.120.6**, vérifiée contre l’API client **2.120.6** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.6 : cinq corrections : en Composer, un dossier du vendor installé remplacé par un paquet npm publié (`build.php.composer_replacements`) ; en PHP, des fichiers ajoutés à l'arbre servi (`build.php.files`) ; en Bundler, une gem forcée au-delà de la plage qu'une autre gem du verrou lui donne (`build.ruby.dependency_overrides`) ; les catalogues Node `node.17`, `node-libraries.11`, `node-yarn.7`, `node-yarn-libraries.4` et `node-npm.9` sur des chaînes d'outils refaites ; le plan de contrôle sur la base Ubuntu 24.04 v2.

## v2.120.5 — 2026-12-09

- **CLI `paas-apps` 2.120.5**, vérifiée contre l’API client **2.120.5** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.5 : cinq corrections : en pnpm 12, une version forcée passe aussi aux instances que le verrou tient comme pair ; en Bun, 1 024 paquets ajoutés au plus, et les plages non tenues nommées d'un coup avec la version forcée qui les fixe ; les catalogues Node `node.16`, `node-yarn.6` et `node-npm.8` (image d'exécution Debian 12 v3, glibc 2.36-9+deb12u15) et `node-yarn-libraries.3` (OpenSSL 4.0.4-r0) ; le SBOM d'une app PHP au vendor commité que le build refait.

## v2.120.4 — 2026-12-09

- **CLI `paas-apps` 2.120.4**, vérifiée contre l’API client **2.120.4** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.4 : cinq corrections : en pnpm, un paquet que les overrides de l'app fixent par le catalogue de pnpm-workspace.yaml (`catalog:`) se monte par l'entrée de ce catalogue ; un journal de build qui n'est pas de l'UTF-8 valide est enregistré ; en Bun, 128 versions forcées au plus ; le catalogue PHP `2026.12.09.php.37` (sqlite-libs 3.54.1-r0) ; le SBOM d'une app PHP ne garde plus le paquet Composer du dossier qu'un paquet placé remplace.

## v2.120.3 — 2026-12-09

- **CLI `paas-apps` 2.120.3**, vérifiée contre l’API client **2.120.3** : le contrat public garde ses 446
  opérations, sans changement.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.3 : cinq corrections : la liste de dépendances produite d'une app se relit avec autant de sources que sa demande en porte (1 024 au plus) ; en Yarn classique, une version forcée remplace un paquet par un autre, publié sous un autre nom (`nom=cible@X.Y.Z`), et le binaire lancé d'une dépendance directe forcée se vérifie sur l'entrée que la liste produite tient pour elle ; en Bun, deux montées d'un même paquet élèvent chacune sa ligne de version ; le catalogue Go `2026.12.08.go.23` (les chaînes d'outils de `go.22`).

## v2.120.2 — 2026-12-08

- **CLI `paas-apps` 2.120.2**, vérifiée contre l’API client **2.120.2** : le contrat public garde ses 446
  opérations, sans changement ; `last_failure` (`paas apps`, `paas apps info`) porte `detail` pour tout refus qui a un
  message, dont le diagnostic d’un plan refusé, sa clé devant.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.2 : trois corrections : une révision pnpm 12 de montées seules garde ce que rien ne monte, et un pair qu'aucun paquet ne fournit suit la montée de l'instance qu'il tenait ; le plan d'une app Bun a 256 Kio, comme celui d'une app pnpm ou Yarn ; le `last_failure` d'une app porte `detail` pour tout refus qui a un message, dont le diagnostic d'un plan refusé.

## v2.120.1 — 2026-12-08

- **CLI `paas-apps` 2.120.1**, vérifiée contre l’API client **2.120.1** : le contrat public garde ses 446
  opérations ; le rapport CVE d’un build (`paas builds cve`) donne `pkg_path` à chaque faille et `path` à chaque faille
  bloquante, le fichier de l’image qui porte le paquet, que la colonne `TARGET` montre.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.1 : cinq corrections : en Bun, les montées et les versions forcées déclarées révisent un `bun.lock` qu'un autre Bun a écrit ; les chaînes d'outils de build sans les HIGH que leurs amonts corrigent (catalogues `2026.12.08.bun.5`, `node.15`, `node-libraries.10` et `go.22`) ; une clé d'overrides pnpm que l'app déclare n'est jamais écrite deux fois ; le refus d'une montée Go garde l'erreur de `go get` entière, et le `last_failure` d'une app porte `detail` ; chaque faille d'un paquet de langage nomme le fichier de l'image qui le porte.

## v2.120.0 — 2026-12-08

- **CLI `paas-apps` 2.120.0**, vérifiée contre l’API client **2.120.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.120.0 : une capacité et cinq corrections : en Bun, `build.bun.runtime_exclude_paths` laisse hors de l'image servie ce qui ne sert qu'au build ; le refus d'une montée Go nomme l'erreur de `go get` ; un vendor PHP livré sans composer.json garde les paquets installés hors de lui, par les greffons d'installation déclarés ; l'image servie par Bun sur OpenSSL 4.0.4 (catalogue `2026.12.07.bun.4`) ; un verrou pnpm reformaté se révise comme pnpm l'écrit ; la production d'une liste porte autant de fichiers que le plan en lit.

## v2.119.5 — 2026-12-07

- **CLI `paas-apps` 2.119.5**, vérifiée contre l’API client **2.119.5** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.5 : une capacité : un dossier de l'arbre qui est un paquet npm publié, sans verrou qui le nomme (une bibliothèque du navigateur copiée dans un arbre PHP), se remplace par une autre version publiée du même paquet (`source.packages.<chemin>.replaces`), après la preuve que le dossier est cette version telle que le registre la publie.

## v2.119.4 — 2026-12-06

- **CLI `paas-apps` 2.119.4**, vérifiée contre l’API client **2.119.4** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.4 : une correction : sur une recette Python Wolfi, les paquets système de `runtime.packages` s'installent de nouveau sans réseau dans l'image servie, y compris pour une app Prisma (`nodejs` et `openssl`) ; ils étaient refusés à la finition depuis le 5 décembre 2026.

## v2.119.3 — 2026-12-06

- **CLI `paas-apps` 2.119.3**, vérifiée contre l’API client **2.119.3** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.3 : cinq changements : une app Python qui utilise Prisma construit son image sans réseau (`build.python.prisma`, la CLI Prisma et ses moteurs servis ; `build.python.build_packages`, des paquets système à l'étape de build) ; le frontend npm d'une recette PHP lit `build.node.dependency_updates` et `build.node.dependency_overrides` ; chaque liste Composer à produire est annoncée au chemin de son projet ; un vendor livré avec ses paquets de développement se reconstruit depuis son verrou ; la révision d'un verrou sans développement n'ajoute plus les paquets de développement des fichiers inclus.
- **Problème connu depuis le 5 décembre 2026** : sur une recette Python Wolfi, les paquets système de `runtime.packages` sont refusés à la finition (`masked in: --no-network`). L'image servie d'une app qui en déclare n'est donc pas produite, y compris une app Prisma, qui exige nodejs et openssl. Une correction est en cours pour la 2.119.4.

## v2.119.2 — 2026-12-05

- **CLI `paas-apps` 2.119.2**, vérifiée contre l’API client **2.119.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.2 : trois corrections : un arbre qui porte plusieurs projets Composer, chacun avec son `composer.lock`, les installe tous (`build.php.composer_projects`) ; en Yarn, une montée déclarée passe quand seuls des paquets que l'image laisse dehors demandent un motif que sa plage refuse ; trois refus Composer disent ce que la configuration doit écrire.

## v2.119.1 — 2026-12-05

- **CLI `paas-apps` 2.119.1**, vérifiée contre l’API client **2.119.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.1 : une correction : le plan d'un arbre PHP livré avec ses bibliothèques, sans installation Composer au build, dont un `installed.json` liste des paquets sans leur dossier, est de nouveau admis ; la 2.119.0 le refusait.

## v2.119.0 — 2026-12-05

- **CLI `paas-apps` 2.119.0**, vérifiée contre l’API client **2.119.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.119.0 : deux ajouts et quatre corrections : `build.node.runtime_exclude_paths` laisse hors de l'image servie, en npm, Yarn et pnpm et par une seule règle, un fichier ou le dossier d'un paquet sous `node_modules` ; `build.python.runtime_exclude_paths` fait de même pour la recette Python déclarée ; un chemin exclu qui passe par un lien arrête le build et nomme le chemin réel ; au scan et au SBOM d'une image PHP, un paquet d'un `installed.json` dont l'image ne tient pas le dossier ne compte plus ; paquets système (ffmpeg 9.1), images .NET, Node et Ruby 4.0 sur OpenSSL 4.0.4.

## v2.118.4 — 2026-12-04

- **CLI `paas-apps` 2.118.4**, vérifiée contre l’API client **2.118.4** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.118.4 : deux corrections : la liste npm que la plateforme produit pour des mises à jour déclarées garde, d'une dépendance qu'elle monte sous le paquet qui la demande, ce que le verrou de l'arbre en écrivait (son `funding`) ; le refus d'un champ qu'une révision du verrou ne peut pas changer nomme ses deux valeurs.

## v2.118.3 — 2026-12-04

- **CLI `paas-apps` 2.118.3**, vérifiée contre l’API client **2.118.3** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.118.3 : trois corrections : une app npm ou Yarn sans service exécute son cycle de vie et crée ses comptes par le moteur ; le projet servi d'un build npm peut se trouver dans un dossier de l'arbre, à côté des autres projets (`build.node.root`) ; un `packageManager` « npm » sans version se lit comme absent.

## v2.118.2 — 2026-12-04

- **CLI `paas-apps` 2.118.2**, vérifiée contre l’API client **2.118.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.118.2 : une correction : la provenance des listes produites sort de l'arbre des tests avant leur préparation.

## v2.118.1 — 2026-12-04

- **CLI `paas-apps` 2.118.1**, vérifiée contre l’API client **2.118.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.118.1 : six corrections : `build.node.runtime_exclude_paths` sur la recette pnpm, pnpm 11.6.0 publié par la
  ligne Node 24 / pnpm, la provenance des listes produites hors du contexte de build, les tags pnpm gardés pendant une
  révision, le remède d'un refus de révision pnpm, et les constats du détecteur de secrets nommés dans le refus du scan.

## v2.118.0 — 2026-12-03

- **CLI `paas-apps` 2.118.0**, vérifiée contre l’API client **2.118.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.118.0 : quatre nouveautés et une correction : les ressources du build servies à l'adresse que le build
  demande (`assets.served_url`), la montée npm du projet servi à côté des autres projets du build et dans la plage des
  overrides de l'app, la chaîne d'outils Python 3.12.16 v5 ; et les mots du refus d'une bibliothèque d'exécution Node.

## v2.117.1 — 2026-12-02

- **CLI `paas-apps` 2.117.1**, vérifiée contre l’API client **2.117.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.117.1 : une correction : le relais MySQL local des apps PHP (1045 pour un compte inconnu, et un compte de
  sha256_password connecté par le relais).

## v2.117.0 — 2026-12-02

- **CLI `paas-apps` 2.117.0**, vérifiée contre l’API client **2.117.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.117.0 : trois ajouts et trois corrections : les extensions PHP dont Composer ignore
  l’exigence (`build.php.composer_ignore_extensions`), un vendor livré mis à jour en place depuis le verrou révisé, et
  en Yarn berry un paquet remplacé par un paquet publié sous un autre nom (`nom=cible@X.Y.Z`) ; le relais MySQL local
  (première connexion après le démarrage du serveur, 1045 pour un compte inconnu) et l’installation de production
  Yarn berry sans les greffons du projet.

## v2.116.2 — 2026-12-02

- **CLI `paas-apps` 2.116.2**, vérifiée contre l’API client **2.116.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.116.2 : une correction : un vendor livré que la plateforme reconstruit retrouve l’autoloader de tous les paquets de
  production de son verrou.

## v2.116.1 — 2026-12-02

- **CLI `paas-apps` 2.116.1**, vérifiée contre l’API client **2.116.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.116.1 : trois corrections : la révision OpenSSL 3.5.10 des recettes PHP, les fichiers générés d’un vendor livré gardés à sa
  reconstruction pour ses paquets inchangés, et les en-têtes déclarés d’une étape HTTP portés aussi par le GET qui lit
  son formulaire.

## v2.116.0 — 2026-12-01

- **CLI `paas-apps` 2.116.0**, vérifiée contre l’API client **2.116.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.116.0 : une clé ajoutée, `runtime.python_package_overrides` (versions forcées des paquets Python de l’image),
  `build.php.composer_moved` étendue (un paquet sans archive pris sur Codeberg ou un hôte GitLab), Yarn 4.12.0 servi, et
  quatre corrections : un module Go utilisé pour deux chemins nommé côté client, un paquet Go qu’aucun binaire n’atteint
  laissé hors du vendor, un contrôle HTTP interrompu par un signal nommé, un fichier de l’arbre absent au démarrage
  classé côté client.

## v2.115.0 — 2026-12-01

- **CLI `paas-apps` 2.115.0**, vérifiée contre l’API client **2.115.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.115.0 : une clé ajoutée, `build.go.module_replacements` (un module Go remplacé par sa branche maintenue), les paquets
  système d’une app Node 24.22.3 servis sur l’image jumelle, et six corrections : un mot de passe annoncé par une commande
  masqué au journal, les listes Yarn berry et Composer produites admises par leurs propres contrôles, les paquets qui
  retiennent une montée Composer nommés, le paquet que pip préparait nommé.

## v2.114.1 — 2026-12-01

- **CLI `paas-apps` 2.114.1**, vérifiée contre l’API client **2.114.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.114.1 : deux corrections, des scripts d’installation sur une liste que la plateforme produit (le lanceur reçoit la liste
  après un séparateur) et de Composer (l’autoload des composer.json qu’inclut un greffon de fusion, porté par le build).

## v2.114.0 — 2026-12-01

- **CLI `paas-apps` 2.114.0**, vérifiée contre l’API client **2.114.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.114.0 : deux clés nouvelles, `build.php.composer_php_from_recipe` (la liste Composer que la plateforme produit, résolue
  contre le PHP de la recette) et `build.python.dependency_overrides` (une version Python forcée au-delà d’une plage
  de l’app) ; les corrections de npm (une majeure forcée), de Composer (greffon de fusion, `vendor-dir` en `./`) et
  de Go (complétion du go.sum).

## v2.113.1 — 2026-11-30

- **CLI `paas-apps` 2.113.1**, vérifiée contre l’API client **2.113.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.113.1 : une racine Node d’exécution absente de l’arbre est refusée et nommée ; le frontal Go d’un catalogue
  ancien se contrôle sur l’image de ce catalogue ; une liste produite pour une autre app est refusée par son origine.

## v2.113.0 — 2026-11-30

- **CLI `paas-apps` 2.113.0**, vérifiée contre l’API client **2.113.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.113.0 : un dossier d’un paquet npm publié se place dans l’arbre (source.packages) ; sur Ruby 4.0, le frontal
  pnpm du verrou de l’arbre (build.toolchains) ; Composer 2.11.3.

## v2.112.5 — 2026-11-30

- **CLI `paas-apps` 2.112.5**, vérifiée contre l’API client **2.112.5** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.5 : une liste pnpm produite garde l’entrée du verrou de l’arbre pour chaque paquet que ses montées et
  ses versions forcées ne touchent pas.

## v2.112.4 — 2026-11-30

- **CLI `paas-apps` 2.112.4**, vérifiée contre l’API client **2.112.4** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.4 : une montée pnpm d’un paquet que tient le catalogue de l’espace de travail est vérifiée au plan et
  montée par la révision ; les lignes pnpm de Node 24 servent le pnpm 12 de l’arbre jusqu’à 12.24.0.

## v2.112.3 — 2026-11-29

- **CLI `paas-apps` 2.112.3**, vérifiée contre l’API client **2.112.3** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.3 : le diagnostic d’une release qui ne reste pas prête cite les lignes du processus arrêté, et la
  sortie en erreur d’un processus déclaré est une piste côté client.

## v2.112.2 — 2026-11-29

- **CLI `paas-apps` 2.112.2**, vérifiée contre l’API client **2.112.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.2 : le commit où la plateforme intègre la liste d’un sous-module déclaré se construit ; le refus
  d’une résolution Composer donne d’abord le problème que Composer nomme.

## v2.112.1 — 2026-11-29

- **CLI `paas-apps` 2.112.1**, vérifiée contre l’API client **2.112.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.1 : la liste des fichiers d’un sous-module déclaré se produit au poussage ; la montée déclarée d’un
  build Gradle l’emporte aussi sur un classpath que le script du build lit pendant son évaluation.

## v2.112.0 — 2026-11-28

- **CLI `paas-apps` 2.112.0**, vérifiée contre l’API client **2.112.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.112.0 : un sous-module déclaré (`source.gitlinks`) se lit
  au plan par la liste de ses fichiers que la plateforme publie ; `build.python.packages` pose un dossier de l’arbre
  sous le nom de paquet que le backend installe ; une extension native maturin se construit hors réseau (catalogue
  `2026.11.28.python.5`) ; les catalogues C `2026.11.28.c.7` et `2026.11.28.c.8` ; un refus n’est plus coupé au
  milieu d’un mot ; la montée déclarée d’un build Gradle l’emporte sur la version que force le build ; une montée
  Composer au-delà d’une exigence exacte est refusée au plan ; le refus d’une fermeture nomme chaque entrée changée.

## v2.111.1 — 2026-11-28

- **CLI `paas-apps` 2.111.1**, vérifiée contre l’API client **2.111.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.111.1 : un plan nomme toutes les montées déclarées qu’il
  refuse, chacune avec son code et ce qui la retient ; le refus d’une montée pnpm nomme aussi la règle `trustPolicy`
  du `pnpm-workspace.yaml` ; le plan de l’installateur montre une migration refusée ; le catalogue Ruby 4.0
  `2026.11.28.ruby40.2`, sur Ruby 4.0.10.

## v2.111.0 — 2026-11-28

- **CLI `paas-apps` 2.111.0**, vérifiée contre l’API client **2.111.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.111.0 : versions forcées en Yarn berry
  (`build.node.dependency_overrides`), une montée Yarn berry sur sa ligne, les révisions de pnpm 11 et 12, les montées
  npm sur un verrou à compléter, un `vendor/` Go refait pour ses montées, la version de Ruby du verrou produit, les
  montées NuGet sans NU1510 ; un refus du plan nomme toujours son code, son chemin et sa raison ; les catalogues .NET
  10.0.115, Node 26 officiel et PHP sur libxml2 2.13.9 ; l’installateur applique les migrations du plan de contrôle.

## v2.110.1 — 2026-11-27

- **CLI `paas-apps` 2.110.1**, vérifiée contre l’API client **2.110.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.110.1 : un vendor livré sans verrou garde ce que sa
  racine remplace ; `build.php.composer_lock_from_vendor` mesurée, utilisable en PHP ; le verrou Ruby d’un arbre de
  modules se produit (les parties qu’un Gemfile évalue, les gems prises sur GitHub, un refus de Bundler qui cite son
  erreur) ; corrections de l’installateur (le chart de mysql-operator lu de l’archive, `install.py test` au fil des
  tests).

## v2.110.0 — 2026-11-26

- **CLI `paas-apps` 2.110.0**, vérifiée contre l’API client **2.110.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.110.0 : un vendor livré sans composer.json ni
  composer.lock se monte (`build.php.composer_lock_from_vendor`), son verrou dérivé de l’inventaire et révisé pour les
  montées ; les archives de l’arbre que nomment un projet pnpm voyagent jusqu’au résolveur ; la recette Rust exécute
  `build.env` ; une étape HTTP envoie un formulaire relu après une pause de 2 s ; corrections de l’enveloppe d’un plan
  pnpm, du paquet forcé que seuls des pairs facultatifs demandaient et du frontal PHP d’une feuille de style.

## v2.109.2 — 2026-11-26

- **CLI `paas-apps` 2.109.2**, vérifiée contre l’API client **2.109.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.109.2 et de ses quatre corrections : à côté de versions
  forcées, une montée déclarée en pnpm d’un paquet qui a plusieurs releases dans le verrou monte de nouveau ; le refus
  d’une instance restée sous une montée déclarée dit ce que le verrou sait de ce qui la tient, et il est imputé à la
  plateforme quand la révision est en faute (pnpm, Bun) ; l’archive d’approvisionnement de la release vient en parties.

## v2.109.1 — 2026-11-26

- **CLI `paas-apps` 2.109.1**, vérifiée contre l’API client **2.109.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.109.1 et de ses quatre corrections : la liste produite pour
  une version limitée à un parent est livrée puis relue ; forcer la version d’un pair en pnpm garde ses dépendants à
  leur version ; un projet pnpm qui nomme une archive de son arbre est refusé avant toute production, l’archive nommée ;
  un backend de l’arbre qui appelle maturin est refusé au plan.

## v2.109.0 — 2026-11-26

- **CLI `paas-apps` 2.109.0**, vérifiée contre l’API client **2.109.0** : le contrat public garde ses 446
  opérations ; il décrit l’adoption de la release que sert une application (`current_release.adopted`, schéma
  `ReleaseAdoption`), que le SDK porte.
- **`paas-apps apps info`** : la ligne `adopted` dit qu’une release que la porte de stabilité avait refusée a été
  adoptée ensuite (l’heure, la raison, la preuve), puis le bloc « Error lifted when the release was adopted » donne
  l’erreur que cette adoption a levée. Sans adoption, rien ne change.
- **Documentation du `paas.xml`** à jour de la plateforme 2.109.0 : une version forcée peut se limiter aux instances
  que demande un parent (`parent>nom@X.Y.Z` ; en npm, `.>nom@X.Y.Z` pour la dépendance du projet lui-même) ; trois
  corrections : le plan d’un gros build voyage une fois et ce build va jusqu’à sa fin ; un plan est borné par ce qui
  le limite vraiment ; un processus qui sort en erreur puis sert de nouveau est la piste du client, son journal.

## v2.108.2 — 2026-11-25

- **CLI `paas-apps` 2.108.2**, vérifiée contre l’API client **2.108.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Pages de la CLI et de l’API** : le guide de la CLI, le guide de l’API et les deux skills donnent la version de la
  CLI, celle de l’API contre laquelle elle est vérifiée et le nombre d’opérations du contrat, comme le README ; ils
  gardaient ceux de leur écriture.
- **Documentation du `paas.xml`** à jour de la plateforme 2.108.2 et de ses quatre corrections : une liste pnpm 12 est
  livrée ; une installation PHP arrêtée à une étape de l’app est rejouée au démarrage suivant ; une release refusée
  puis adoptée le dit, avec l’erreur levée ; sous pnpm 12, des montées face à des overrides écrits en flux sont
  refusées avant toute production.

## v2.108.1 — 2026-11-25

- **CLI `paas-apps` 2.108.1**, vérifiée contre l’API client **2.108.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.108.1 et de ses sept corrections : le plan d’une app PHP
  à frontal Node porte une seule identité ; une liste Bun produite ne change que les paquets déclarés ; la production
  npm garde une archive d’étiquette GitHub ; pnpm porte les correctifs du verrou quand seules des versions sont
  forcées ; pnpm 12 révise le verrou sans le dédupliquer ; le résolveur pnpm a le tas de son étape ; une montée npm
  d’un paquet que les overrides de l’app fixent est refusée au plan.

## v2.108.0 — 2026-11-25

- **CLI `paas-apps` 2.108.0**, vérifiée contre l’API client **2.108.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.108.0 : les versions forcées en Bun
  (`build.bun.dependency_overrides`) et en pnpm (`build.node.dependency_overrides`, déclarées là où le pnpm de l’app
  lit ses overrides) ; les montées npm à côté d’un instantané du registre et d’un correctif de verrou publiés ; trois
  corrections : le plan d’une app PHP à frontal Node, les listes Bun produites, les overrides que lit pnpm 10.

## v2.107.5 — 2026-11-24

- **CLI `paas-apps` 2.107.5**, vérifiée contre l’API client **2.107.5** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.5, quatre corrections : le Node à déclarer nommé
  d’abord quand la plateforme doit produire la liste de dépendances ; la correction de sécurité d’une app Go à
  frontal Node, qui déclare le Node de son catalogue ; Ruby 4.0 sur une ligne à elle (catalogue
  `2026.11.24.ruby40.1`), sur des images corrigées ; le refus d’un instantané npm qui nomme l’entrée manquante. Les
  exemples et le squelette Node sont redéclarés sur Node 24.22.3.

## v2.107.4 — 2026-11-24

- **CLI `paas-apps` 2.107.4**, vérifiée contre l’API client **2.107.4** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.4, six corrections : la ligne npm de Node 24 sur une
  chaîne qui porte `make` et npm à son chemin habituel ; le frontal PHP construit après Composer, sur le Node du runtime
  de la recette npm ; les frontaux des recettes Go préparés et testés sur Node 24.22.3 (catalogues go.18 et go126.5) ;
  le runtime git des recettes Go 1.26 ; l’enveloppe du plan d’un monorepo Yarn ; la reprise des étapes de la purge.

## v2.107.3 — 2026-11-24

- **CLI `paas-apps` 2.107.3**, vérifiée contre l’API client **2.107.3** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.3, six corrections : les tests d’une app Go à frontal
  pnpm ; le `/tmp` du pod de test, collant, et le `HOME` et les caches du locataire à lui ; la purge d’une app supprimée
  juste après son build ; Forgejo Actions coupé, qui bloquait l’intégration de certaines listes produites ; le refus
  d’un Node non servi, qui nomme la version à déclarer ; le code d’un refus gardé hors d’une restauration réussie.

## v2.107.2 — 2026-11-24

- **CLI `paas-apps` 2.107.2**, vérifiée contre l’API client **2.107.2** : le contrat public garde ses 446
  opérations ; la récupération d’une app supprimée (`GET /v1/apps/{app_id}/recovery`) donne sa dernière restauration
  (`last_restore` : génération, état, code du refus, heure).
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.2, cinq corrections : une restauration refusée une
  première fois laisse l’app restaurable ; la montée d’un paquet Yarn Berry produit sa liste quand le verrou applique
  des correctifs, et le plan hors ligne lit les espaces de travail comme la plateforme ; les six recettes Node 24
  servies passent à Node 24.22.3 (une app qui déclare 24.20.0 se redéclare en 24.22.3) ; Yarn 4.18.0 publié sur
  Node 24 ; Bun sur le Node 24.22.3 de Wolfi.

## v2.107.1 — 2026-11-23

- **CLI `paas-apps` 2.107.1**, vérifiée contre l’API client **2.107.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.1, cinq corrections : les lignes mesurées de
  `build.php.test_manifests` dans la référence ; la montée d’un paquet Yarn Berry dans un monorepo lit chaque espace
  de travail, à toute profondeur ; une release d’une autre image rend ses réplicas à une app qu’une quarantaine avait
  laissée à 0 ; une faille d’un composant que seul un SBOM embarqué dans l’image déclare n’est plus comptée à l’app ;
  Yarn 4.18.0 publié sur Node 22 (catalogue `2026.11.23.node-yarn-berry-22.2`).

## v2.107.0 — 2026-11-23

- **CLI `paas-apps` 2.107.0**, vérifiée contre l’API client **2.107.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.107.0 : `ignoreWorkspaceCycles` admis dans
  `pnpm-workspace.yaml` ; le générateur de secrets `base64url` ; `accounts[].after_create`, la commande qui donne son
  rôle à un compte déclaré, une seule fois ; `build.php.test_manifests`, un manifeste d’outils de test jamais installé ;
  un `vendor/` commité sans `installed.json` lu par son `installed.php` ; `storage.writable` et `storage.removable`
  exécutés par la recette npm ; les montées et versions forcées npm sur un verrou à espaces de travail ; deux
  corrections : les tests Go lisent leurs modules depuis le proxy, le verrou de `build.node.runtime_dependencies` est
  vérifié à l’acquisition.

## v2.106.2 — 2026-11-23

- **CLI `paas-apps` 2.106.2**, vérifiée contre l’API client **2.106.2** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.106.2 : `paas config plan` joue les contrôles de
  `source.ignore` à côté d’une liste de dépendances à produire ; la montée déclarée d’un module que l’amont remplace
  par lui-même donne leurs lignes `go.sum` aux modules qu’il fait monter ; un projet Python qui construit sa propre
  extension native est refusé au plan, nommé ; le correctif intégré de Yarn sur un paquet alias est lu hors ligne ;
  `build.php.composer_version` est contrôlée dans tous les modes.

## v2.106.1 — 2026-11-23

- **CLI `paas-apps` 2.106.1**, vérifiée contre l’API client **2.106.1** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.106.1 : `paas config plan` nomme une configuration qui ne
  valide pas (son code, code de sortie 1) au lieu de refuser un lien qu’elle déclare ; `source.limits.archive_files`
  atteint la préparation pnpm ; la montée déclarée d’un module que l’amont remplace par lui-même reçoit ses lignes
  `go.sum`.

## v2.106.0 — 2026-11-22

- **CLI `paas-apps` 2.106.0**, vérifiée contre l’API client **2.106.0** : le contrat public garde ses 446
  opérations ; la réponse de la suppression d’une app (`DELETE /v1/apps/{app_id}`) gagne `terms`, ce que la
  suppression implique : le délai pendant lequel l’app se restaure, puis l’effacement (`DeleteAppResponse.terms`
  dans le SDK).
- **Documentation du `paas.xml`** à jour de la plateforme 2.106.0 : `web.extensionless` pour les sites publiés ;
  `healthcheck.startup_failure_threshold` raccordé pour toutes les recettes, son budget borné par les 600 s d’un
  déploiement ; `minimumReleaseAgeStrict` dans `pnpm-workspace.yaml` ; un lien symbolique de `source.ignore` se
  déclare par la SHA-256 de son blob ; le plan nomme le refus d’un Dockerfile déclaré qui a changé avant une liste
  de dépendances à produire.

## v2.105.0 — 2026-11-21

- **CLI `paas-apps` 2.105.0**, vérifiée contre l’API client **2.105.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.105.0 : catalogues Python `2026.11.21.python.4` et
  `2026.11.21.python.2` (base des fuseaux horaires dans les images d’exécution, images de construction mesurées) ;
  les Services des apps en IPv4 seule ; les tests écrivent leurs fichiers temporaires sur le système de fichiers de
  l’arbre, et le refus d’une préparation des tests nomme l’étape, l’espace de travail npm et l’erreur système.

## v2.104.0 — 2026-11-21

- **CLI `paas-apps` 2.104.0**, vérifiée contre l’API client **2.104.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.104.0 : `build.node.archive_profile`
  (`large-browser-assets-v1`) vaut aussi pour le frontal npm d’un build Go ; la révision d’un verrou Composer passe
  outre la borne haute de PHP sous `build.php.composer_ignore_php_upper_bound` ; un générateur `go run` d’un module
  que `build.go.module_updates` monte se lance à la version montée ; `/favicon.ico` va à l’app.

## v2.103.0 — 2026-11-21

- **CLI `paas-apps` 2.103.0**, vérifiée contre l’API client **2.103.0** : le contrat public garde ses 446
  opérations, inchangées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.103.0 : `build.node.toolchain_pins` (`served`) sert
  par la recette les épingles d’outils d’un projet npm (`packageManager`, `engines`) ; la plateforme complète un
  `package-lock.json` à espaces de travail ; un pair que `npm ci` garde hors de sa plage n’exige plus
  `--legacy-peer-deps` ; le plan d’un build Go avec son frontal a 256 Kio.

## v2.102.0 — 2026-11-20

- **CLI `paas-apps` 2.102.0**, vérifiée contre l’API client **2.102.0** : le contrat public garde ses 446
  opérations ; un port déclaré (`TcpPortSpec`) peut porter la publication que demande un tunnel
  (`tunnel_request`, facultatif).
- **Documentation du `paas.xml`** à jour de la plateforme 2.102.0 : le service `tunnel` dans les `services`
  (ses `ports`, `address` `shared` ou `dedicated`) publie des ports de l’app après l’accord de l’exploitant ;
  `build.node.install_scripts` s’applique au frontal npm ou pnpm d’un build Go ; les correctifs pnpm que cite
  `patchedDependencies` se lisent là où l’arbre les range.

## v2.101.2 — 2026-11-20

- **CLI `paas-apps` 2.101.2**, vérifiée contre l’API client **2.101.2** : le contrat public est inchangé (446
  opérations).
- **Documentation du `paas.xml`** à jour de la plateforme 2.101.2 : `tcp_ports[].port` y est décrit tel qu’il est,
  de 1 à 65535, SSH 22 compris.

## v2.101.1 — 2026-11-20

- **CLI `paas-apps` 2.101.1**, vérifiée contre l’API client **2.101.1** : `paas-apps volumes release <nom> --app
  <app> --confirm <app>` libère un volume réservé (`storage.volumes`) : il quitte les processus de l’app, qui
  redémarrent sans lui, sa réservation est retirée, ses données restent dans le volume jusqu’à sa suppression ; le
  contrat public passe à 446 opérations.
- **Documentation du `paas.xml`** à jour de la plateforme 2.101.1 : tout port se déclare dans `tcp_ports`, de 1 à
  65535, SSH 22 compris ; l’accord de l’opérateur l’ouvre sur l’adresse privée de l’app ou le publie par le tunnel
  de la plateforme, qui lui passe ses clients avec leur adresse réelle ; pnpm installe un projet juste après une
  étape nommée (`build.node.projects_after`) ; le frontal Yarn d’un build Go peut poser sa version.

## v2.100.0 — 2026-11-19

- **CLI `paas-apps` 2.100.0**, vérifiée contre l’API client **2.100.0** : le contrat public est inchangé (445
  opérations).
- **Documentation du `paas.xml`** à jour de la plateforme 2.100.0 : une app Go pose une sortie de son build à une
  cible sous `/app`, à côté de son binaire (`build.go.outputs`) ; un processus Python lance le programme d’un paquet
  système déclaré par son chemin absolu ; le relais local d’un service porte les gros envois ; le journal d’une app
  masque aussi la sortie d’une commande citée.

## v2.99.3 — 2026-11-18

- **CLI `paas-apps` 2.99.3**, vérifiée contre l’API client **2.99.3** : le contrat public est inchangé (445
  opérations).
- **Documentation du `paas.xml`** à jour de la plateforme 2.99.3 : le journal d’une app ne cite plus la réponse d’une
  étape HTTP qui passe, et masque celle d’une étape refusée ; les clés d’hôte d’un serveur SSH ne restent plus dans
  l’image ; un lien d’une app Go est jugé sur l’image servie, et la racine d’un volume n’est pas une destination de
  copie.

## v2.99.2 — 2026-11-18

- **CLI `paas-apps` 2.99.2**, vérifiée contre l’API client **2.99.2** : une opération de plus au contrat public, la
  livraison qu’une production de liste refusée garde (la liste candidate, son outil, ses sources) :
  `GET /v1/apps/{app_id}/dependency-lists/{list_id}/delivery`, méthode `get_delivery` du SDK, et
  `paas-apps api call`.
- **Documentation du `paas.xml`** à jour de la plateforme 2.99.2 : `source.limits.input_files` (les manifestes et
  les verrous que la détection lit, pour un monorepo), les listes que la plateforme produit hors du budget d’entrée,
  les comptes déclarés après l’installation, la remise à neuf sans shell.

## v2.99.1 — 2026-11-18

- **CLI `paas-apps` 2.99.1**, vérifiée contre l’API client **2.99.1** : mêmes commandes et même contrat public que
  2.98.0.
- **Documentation du `paas.xml`** à jour de la plateforme 2.99.1 : extensions publiées qu’une app ajoute à sa base
  PostgreSQL réservée (`services.<nom>.extensions`), montées déclarées par ligne en npm et en pnpm
  (`build.node.dependency_updates`), autres projets pnpm sans espace de travail à eux (`build.node.projects`),
  correctifs pnpm (`patchedDependencies`) dans la liste produite, cause d’un refus 409 des identifiants initiaux.

## v2.98.0 — 2026-11-18

- **CLI `paas-apps` 2.98.0**, vérifiée contre l’API client **2.98.0** : mêmes commandes et même contrat public que
  2.92.1. `api call … -o FICHIER` écrit le fichier en 0600 : seul son propriétaire le lit, même s’il existait déjà ;
  une réponse peut porter des identifiants (`get_addon_credentials_by_id` : ceux de la base d’une app), comme
  `paas db credentials --output` de la CLI de la plateforme.
- **Documentation du `paas.xml`** à jour de la plateforme 2.98.0 : versions forcées au-delà des plages (npm, Yarn
  classique, Composer : `build.node.dependency_overrides`, `build.php.composer_overrides`), modules Go pris dans
  l’arbre (`build.go.local_modules`) et pseudo-versions des montées Go, autres projets pnpm (`build.node.projects`),
  frontal des recettes Python et Ruby (`web.front`), confiance d’un service (`services.<nom>.trust`), paquets Python
  et programmes des paquets système (`runtime.python_packages`), archives codeload de Yarn classique.

## v2.92.1 — 2026-11-16

- **CLI `paas-apps` 2.92.1**, vérifiée contre l’API client **2.92.1** : mêmes commandes et même contrat public
  que 2.92.0.
- **Documentation du `paas.xml`** à jour de la plateforme 2.92.1 : une variable `OTEL_*` que l’`env` du `paas.xml`
  déclare reste celle de l’app ; avec son point d’arrivée OTLP/HTTP, la plateforme pose
  `OTEL_EXPORTER_OTLP_PROTOCOL` = `http/protobuf` ; le résumé d’un build qu’un refus documenté arrête commence par
  ce refus et son détail ; la réanalyse quotidienne lit l’image telle qu’elle est servie.

## v2.92.0 — 2026-11-16

- **CLI `paas-apps` 2.92.0**, vérifiée contre l’API client **2.92.0** : mêmes commandes et même contrat public
  que 2.91.3.
- **Documentation du `paas.xml`** à jour de la plateforme 2.92.0 : `build.php.composer_vendor_exclude` retire de
  l’image servie des fichiers du vendor que l’app n’exécute pas ; les binaires précompilés que l’app ou ses
  dépendances livrent sont nommés au client dans un refus du scan ; un fichier que Node 22 et plus charge comme un
  module ES par `require` est refusé par son nom, avec la voie ; chaque sortie déclarée est vérifiée là où elle est
  copiée ; une variable `OTEL_*` posée par `paas config set` reste celle de l’app (celles de l’`env` du
  `paas.xml` pas encore).

## v2.91.3 — 2026-11-15

- **CLI `paas-apps` 2.91.3**, vérifiée contre l’API client **2.91.3** : mêmes commandes et même contrat public
  que 2.91.2.
- **Documentation du `paas.xml`** à jour de la plateforme 2.91.3 : en Yarn classique, une montée de dépendance
  vise la ligne majeure de sa version et `build.node.runtime_dependencies` est raccordé ; le binaire d’esbuild
  avant 0.13 écrit par la plateforme depuis son archive déclarée dans `assets` ; des échecs de build Node nommés
  (sous-chemin qu’un paquet n’exporte pas, adresse refusée pendant un script d’installation).

## v2.91.2 — 2026-11-15

- **CLI `paas-apps` 2.91.2**, vérifiée contre l’API client **2.91.2** : mêmes commandes et même contrat public
  que 2.91.1 ; `apps security-updates` montre aussi la dernière réanalyse quotidienne de l’image servie.
- **Documentation du `paas.xml`** à jour de la plateforme 2.91.2 : client et moteurs de Prisma en npm, pnpm et
  Yarn classique (`assets`) ; réanalyse quotidienne de l’image servie ; refus nommé des capacités Linux non
  accordées ; montées de modules Go qui se contredisent nommées.

## v2.91.1 — 2026-11-15

- **CLI `paas-apps` 2.91.1**, vérifiée contre l’API client **2.91.1** : mêmes commandes et même contrat public
  que 2.91.0 ; `apps security-updates` montre aussi les alertes des paquets système (`runtime.packages`) qu’une
  liste plus récente corrige.
- **Documentation du `paas.xml`** à jour de la plateforme 2.91.1 : script de démarrage d’un Dockerfile posé par
  un `COPY` ; dépôts Maven qui ne répondent pas écartés de la production de la liste ; révision des services avec
  l’extension PostgreSQL `bloom` ; Yarn classique avec OpenSSL 3 (`build.node.runtime_libraries`) et moteurs de
  Prisma déclarés dans `assets` ; mises à jour de sécurité des paquets système.

## v2.91.0 — 2026-11-14

- **CLI `paas-apps` 2.91.0**, vérifiée contre l’API client **2.91.0** : mêmes commandes et même contrat public
  que 2.90.0.
- **Documentation du `paas.xml`** à jour de la plateforme 2.91.0 : dépendances Git d’un verrou Yarn classique
  installées depuis leur archive déclarée (`build.node.git_archives`) ; `build.node.ignore_engines` (installer
  sans le contrôle `engines` des dépendances) ; paquets Go écrits par le frontend Node d’un build Go ; montées
  Composer réservées à `composer-install-lock-v1` ; bibliothèques Go signées installées avec `pkg-config`.

## v2.90.0 — 2026-11-14

- **CLI `paas-apps` 2.90.0**, vérifiée contre l’API client **2.90.0** : mêmes commandes et même contrat public
  que 2.88.0.
- **Documentation du `paas.xml`** à jour de la plateforme 2.90.0 : `build.python.wheel_origins` (les origines
  des roues qu’un `uv.lock` épingle par leur adresse) ; PHP 8.5 servi par Apache, la configuration lue par le
  build ; montées Composer d’un projet en sous-dossier et à côté d’un dépôt `package` ; paquets Composer sans
  archive pris sur leur forge ; montées Python écrites comme l’index les publie, et à côté de l’index de PyTorch ;
  verrou Yarn d’un projet à espaces de travail produit par la plateforme ; Meteor (serveur du bundle sans réseau,
  Dockerfile déclaré, services liés).

## v2.88.0 — 2026-11-14

- **CLI `paas-apps` 2.88.0**, vérifiée contre l’API client **2.88.0** : mêmes commandes et même contrat public
  que 2.87.0 ; le contrat `openapi.yaml` nomme l’API contre laquelle il est vérifié (2.88.0).
- **Documentation du `paas.xml`** à jour de la plateforme 2.88.0 : `build.static.fallback` (le repli d’une
  application monopage) ; mises à jour npm à côté des archives Git, mises à jour Composer avec un `vendor` livré
  reconstruit ; verrous Yarn incomplets réparés par la plateforme ; index PyTorch des builds pour processeur ;
  correctifs de verrou et instantanés du registre publiés comme données, désignés par leur empreinte.

## v2.87.0 — 2026-11-13

- **CLI `paas-apps` 2.87.0**, vérifiée contre l’API client **2.87.0** : mêmes commandes et même contrat public
  que 2.86.0.
- **Documentation du `paas.xml`** à jour de la plateforme 2.87.0 : un arbre poussé sans configuration est lu
  comme sa famille, jamais reconnu à ses fichiers ; les variables qu’une image lit pour sa base se déclarent
  depuis les champs du service (`services.*.env`) ; catalogue PHP `2026.11.13.php.32` (libpq 18.7 dans les
  images qui chargent pgsql, zlib 1.4 dans les images PHP 8.5).

## v2.86.0 — 2026-11-13

- **CLI `paas-apps` 2.86.0**, vérifiée contre l’API client **2.86.0**.
- **`paas-apps apps info`** : une plage de ports s’affiche par son premier et son dernier port
  (`port 49152-49200/udp open 10.0.0.41:49152-49200`), sur l’adresse privée propre à l’application.
- **`paas-apps apps list`** et **`apps info`** : une application sans processus web (un worker, un serveur TCP, des
  crons seuls) le disent (`no web process`) au lieu de présenter son adresse comme un site.
- **`paas-apps apps reset-state`** : remet une application à l’état neuf et rejoue son installation ; avec
  `--volumes`, les données de ses services décrits et ses volumes sont mis de côté, jamais effacés.
- **`paas-apps run NOM`** : lance un job que l’application déclare et le suit jusqu’à sa fin.
- **`paas-apps builds cve`** dit la base de failles qui a servi au scan, sa date et son âge.
- **`paas-apps builds bases`** : une révision remplacée affiche `superseded`, sans échéance.
- **`paas-apps ps`** : un cron donne son planning et son état, `scheduled` entre deux exécutions, `running`
  pendant l’une d’elles, `suspended` quand il est suspendu.
- **`paas-apps secrets provide`** dit ce que devient la valeur quand une release est déjà servie : ses processus
  ont redémarré pour la lire, ou la liront à leur prochain démarrage ; sinon la release suivante la lira, ou elle
  est gardée, avec ce qu’il faut relancer.
- **Contrat public** de l’API 2.86.0 : les fonctions et leurs appels enregistrés, les factures émises et leur PDF, les
  sauvegardes des services, les ports TCP privés ou routés, la base de failles d’un rapport de scan,
  le planning d’un cron (`schedule`), ce qu’atteint une valeur fournie (`reached`) et si le quota du palier gratuit
  s’applique (`enforced`), si une application a un processus web (`web`) et l’état `sleeping` d’une application
  dont aucun processus ne tourne, la plage d’un port TCP (`port_end`) et l’adresse où elle s’ouvre (`address`), le
  texte qu’une sonde attend dans la réponse (`expect_body`).
- **Documentation du `paas.xml`** à jour de la plateforme 2.86.0 : étapes de build PHP, montées Composer déclarées,
  MariaDB par le relais local en PHP, catalogues PHP 2026.11.10.php.28 et php.29 (recette avec brotli), installation
  sans navigateur avec le compte initial généré, build Java par Ant avec les dépendances qu’Ivy résout, processus à
  image propre à côté d’un cycle de vie, release et maintenance d’une app à processus d’image propre, relais local
  PostgreSQL, exceptions CVE nommées par l’identifiant de leur base d’avis, quota d’une installation qui ne limite
  rien, usage compté jusqu’à la purge d’une app, service d’un module autonome en pnpm (`build.node.standalone`), projets .NET construits avant la publication
  (`build.dotnet.prebuild`), frontal Bun d’un build Go, frontal Yarn berry d’un build Java ou .NET, but Maven
  nommé par son exécution (`build.jvm.goals`), montées de version déclarées en Java et en .NET
  (`build.jvm.dependency_updates`, `build.dotnet.dependency_updates`), copies de stockage remplacées à chaque
  démarrage ou une fois par commit (`storage.seeds` en `always` ou `once`), vérifications HTTP
  (`lifecycle.http_checks`) aussi en PHP, Python et Ruby et le refus `lifecycle_http_check_failed`, catalogue PHP
  2026.11.12.php.30 (Apache httpd 2.4.71) ; et de 2.82.0 à 2.86.0 : plages de ports TCP sur une adresse propre à
  l’application (`tcp_ports[].port_range`, `{{app.tcp_address}}`), téléchargements d’un Dockerfile servis par la
  plateforme, PHP 8.5 (catalogue php.31), Node 26 avec pnpm (node26.1), frontal Yarn avec cgo d’un build Go
  (go.14), montées Gradle et Python, listes `build.python.requirements_files`, `source.vendored_node_modules`,
  projet pnpm sous la racine (`build.node.root`), sonde qui lit la réponse (`healthcheck.expect_body`).

## v2.75.0 — 2026-11-06

- **CLI `paas-apps` 2.75.0**, vérifiée contre l’API client **2.75.0**.
- **`paas-apps secrets rotate --service NOM`** : un nouveau mot de passe pour un service que la plateforme réserve à
  l’application (une PostgreSQL de son `paas.xml`), changé dans la base et dans l’application, dont les processus
  redémarrent ; l’ancien est refusé. Aucune valeur ne circule.
- **`paas-apps apps info`** nomme les secrets de l’application trouvés en clair et pas remplacés depuis : où, quand, et
  la marche à suivre ; jamais la valeur.
- **`paas-apps builds cve`** dit ce que le SBOM a lu des paquets Composer d’une application PHP, et où.
- **Contrat public** : l’opération `rotate_service`, le champ `exposed_secrets` d’une application, et les états d’une
  release décrits (`building`, `deploying`, `awaiting_secrets`, `ready`, `superseded`, `crashloop`, `failed`).
- **Documentation du `paas.xml`** à jour de la plateforme 2.75.0.

## v2.74.69 — 2026-11-06

- **CLI `paas-apps` 2.74.69**, vérifiée contre l’API client **2.74.69** ; contrat public inchangé.
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.69 : front en WebAssembly d’une app Rust (`build.rust.wasm`).

## v2.74.67 — 2026-11-06

- **CLI `paas-apps` 2.74.67**, vérifiée contre l’API client **2.74.67** ; contrat public inchangé.
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.67 : applications C et C++, .NET, Java, Bun, Perl, Elixir,
  Ruby 4.0, monorepos Node, secret généré `password-symbols`.

## v2.74.31 — 2026-11-04

- **CLI `paas-apps` 2.74.31**, vérifiée contre l’API client **2.74.31**.
- **`paas-apps apps info`** dit les ports autres que le web d’une app, leur état et leur adresse (champ `tcp_ports` de l’app).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.31 : `tcp_ports`, `runtime.packages`, Rust.

## v2.74.23 — 2026-11-04

- **CLI `paas-apps` 2.74.23**, vérifiée contre l’API client **2.74.23** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.23.

## v2.74.22 — 2026-11-03

- **CLI `paas-apps` 2.74.22**, vérifiée contre l’API client **2.74.22** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.22.

## v2.74.21 — 2026-11-03

- **CLI `paas-apps` 2.74.21**, vérifiée contre l’API client **2.74.21** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.21.

## v2.74.16 — 2026-11-03

- **CLI `paas-apps` 2.74.16**, vérifiée contre l’API client **2.74.16** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.16.

## v2.74.3 — 2026-11-03

- **CLI `paas-apps` 2.74.3**, vérifiée contre l’API client **2.74.3** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.3.

## v2.74.2 — 2026-11-03

- **CLI `paas-apps` 2.74.2**, vérifiée contre l’API client **2.74.2** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.2.

## v2.74.1 — 2026-11-03

- **CLI `paas-apps` 2.74.1**, vérifiée contre l’API client **2.74.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.74.1 : la recette Python 3.14.10,
  les lanceurs que l’app déclare, une liste produite à côté d’un `uv.lock`, les apps
  de crons seuls `scheduled`, et l’installation HTTP PHP (délai, redirections, `direct`).

## v2.73.12 — 2026-11-02

- **CLI `paas-apps` 2.73.12**, vérifiée contre l’API client **2.73.12** (437
  opérations, inchangées).
- **SDK** : le composant `ProcessSpec` (les processus d’un déploiement) a le champ
  facultatif `name`, le nom que le `paas.xml` donne au processus.
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.12 : `paas logs --process`
  trouve un processus par son nom, les exécutions d’un cron comprises.

## v2.73.11 — 2026-11-02

- **CLI `paas-apps` 2.73.11**, vérifiée contre l’API client **2.73.11** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.11 : une app Node sans
  processus web (un worker, ou des crons seuls) est servie en npm et en pnpm.

## v2.73.10 — 2026-11-02

- **CLI `paas-apps` 2.73.10**, vérifiée contre l’API client **2.73.10** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.10 : l'arbre construit
  des tests (`build.test.tree` = `built`) est extrait du registre.

## v2.73.9 — 2026-11-02

- **CLI `paas-apps` 2.73.9**, vérifiée contre l’API client **2.73.9** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.9 : en pnpm, l'arbre
  servi garde les liens de l'arbre de build dont il a déjà la cible.

## v2.73.8 — 2026-11-02

- **CLI `paas-apps` 2.73.8**, vérifiée contre l’API client **2.73.8** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.8 : l'export de
  l'arbre construit pour les tests (`build.test.tree` = `built`) est borné à 600 s.

## v2.73.7 — 2026-11-02

- **CLI `paas-apps` 2.73.7**, vérifiée contre l’API client **2.73.7** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.7 : une app pnpm qui
  déclare `build.node.runtime_libraries` = `openssl3` est servie avec OpenSSL 3.

## v2.73.6 — 2026-11-01

- **CLI `paas-apps` 2.73.6**, vérifiée contre l’API client **2.73.6** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.6 : au build d'une
  app Node, l'adresse de l'app dans `build.env` et les secrets de `build.secrets`.

## v2.73.5 — 2026-11-01

- **CLI `paas-apps` 2.73.5**, vérifiée contre l’API client **2.73.5** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.5 : une étape HTTP
  du cycle de vie qui attend une redirection (Go, Node) lit la réponse même.

## v2.73.4 — 2026-11-01

- **CLI `paas-apps` 2.73.4**, vérifiée contre l’API client **2.73.4** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.4 : en PHP, un lien
  de stockage dont le chemin est écrit par l’installation Composer remplace ce
  chemin au build.

## v2.73.3 — 2026-11-01

- **CLI `paas-apps` 2.73.3**, vérifiée contre l’API client **2.73.3** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.3 : les tests
  peuvent tourner dans le dossier de travail de l’image construite
  (`build.test.tree` = `built`) ; ils voient l’environnement que déclare leur
  image de test.

## v2.73.2 — 2026-11-01

- **CLI `paas-apps` 2.73.2**, vérifiée contre l’API client **2.73.2** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.2 : une dépendance
  npm groupée transitive (`inBundle`) n’est plus refusée à la préparation quand
  le plan l’admet.

## v2.73.1 — 2026-11-01

- **CLI `paas-apps` 2.73.1**, vérifiée contre l’API client **2.73.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.1 : les builds de
  Node 22 et de Node 16 en npm et en Yarn classique passent la préparation ;
  l’installation des recettes Symfony Flex ne lit plus les dépôts Composer du
  projet.

## v2.73.0 — 2026-11-01

- **CLI `paas-apps` 2.73.0**, vérifiée contre l’API client **2.73.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.73.0 : la plateforme
  installe les recettes Symfony Flex (`composer recipes:install`), un dossier
  déclaré dans `build.php.composer_written` vaut pour le contrôleur frontal, une
  entrée npm sans `resolved` est complétée depuis le registre.

## v2.72.3 — 2026-11-01

- **CLI `paas-apps` 2.72.3**, vérifiée contre l’API client **2.72.3** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.72.3 : un hôte qu’un
  build pnpm ou PHP sans réseau ne peut joindre est imputé au client, à déclarer
  dans `assets` (`ENV_ASSET_HOST_UNDECLARED`).

## v2.72.2 — 2026-11-01

- **CLI `paas-apps` 2.72.2**, vérifiée contre l’API client **2.72.2** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.72.2 : les scripts
  d’installation déclarés (`build.node.install_scripts`) tournent aussi pour un
  paquet installé comme dépendance d’une dépendance (magasin virtuel de pnpm),
  dans chacune de ses copies installées.

## v2.72.1 — 2026-11-01

- **CLI `paas-apps` 2.72.1**, vérifiée contre l’API client **2.72.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.72.1 : un plan pnpm
  qui déclare des ressources (`assets`) ou des scripts d’installation
  (`build.node.install_scripts`) n’est plus refusé pour sa taille : il voyage
  compressé, jusqu’à 128 Kio.

## v2.72.0 — 2026-11-01

- **CLI `paas-apps` 2.72.0**, vérifiée contre l’API client **2.72.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.72.0 :
  - les ressources que le build télécharge se déclarent (`assets` : adresse
    https, SHA-256, en-têtes de la requête) ; un miroir local les sert à leur
    adresse pendant le build sans réseau, dans les recettes pnpm et, en PHP, à
    l’installation Composer des greffons déclarés (recettes Symfony Flex
    comprises) ;
  - pnpm : `build.node.install_scripts` nomme les paquets dont la plateforme
    lance les scripts d’installation, sans réseau ;
  - Node : un paquet de production dont le binaire natif ne vient que de son
    script d’installation est refusé au plan, sauf s’il est déclaré dans
    `build.node.native_unused` ;
  - Node 22.23.4 et Node 16.20.2 en npm et en Yarn classique.

## v2.71.2 — 2026-10-31

- **CLI `paas-apps` 2.71.2**, vérifiée contre l’API client **2.71.2** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.71.2 : un dossier
  que l’installation Composer crée au-dessus d’un chemin d’installation d’un
  paquet (un thème installé dans `themes/<thème>`) n’est plus refusé comme
  écriture non déclarée.

## v2.71.1 — 2026-10-31

- **CLI `paas-apps` 2.71.1**, vérifiée contre l’API client **2.71.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.71.1 :
  `build.test.image` décrit tel qu’il est (les tests tournent sur l’arbre Git) ;
  les formes Python du point d’entrée d’un processus.

## v2.71.0 — 2026-10-31

- **CLI `paas-apps` 2.71.0**, vérifiée contre l’API client **2.71.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.71.0 : en PHP,
  `build.php.composer_written` (ce que l’installation Composer écrit dans
  l’arbre), la page de la racine web sans contrôleur frontal et les scripts du
  vendor ; en Node, le module rendu au build ; les sites statiques déclarés.

## v2.70.0 — 2026-10-31

- **CLI `paas-apps` 2.70.0**, vérifiée contre l’API client **2.70.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.70.0 (aucune option
  changée).

## v2.69.0 — 2026-10-31

- **CLI `paas-apps` 2.69.0**, vérifiée contre l’API client **2.69.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.69.0 (aucune option
  changée).

## v2.68.0 — 2026-10-30

- **CLI `paas-apps` 2.68.0**, vérifiée contre l’API client **2.68.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.68.0 (aucune option
  changée).

## v2.67.1 — 2026-10-30

- **CLI `paas-apps` 2.67.1**, vérifiée contre l’API client **2.67.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.67.1 (aucune option
  changée).

## v2.67.0 — 2026-10-30

- **CLI `paas-apps` 2.67.0**, vérifiée contre l’API client **2.67.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.67.0 (aucune option
  changée).

## v2.66.4 — 2026-10-30

- **CLI `paas-apps` 2.66.4**, vérifiée contre l’API client **2.66.4** (437
  opérations ; `get_health` répond aussi 503, avec le même corps).
- **`paas-apps health`** : l’état de chaque dépendance (`db`, `redis`, `kube`)
  est mesuré par l’API : `ok`, `error`, `timeout` ou `not_configured`. Quand sa
  base ne répond pas, l’API répond 503 et `status: unavailable` : la commande
  affiche l’état, puis sort avec le code 6 ; `degraded` sort avec 0.
- **SDK** : un code que le contrat déclare avec le corps de succès (le 503 de
  `get_health`) est rendu comme une réponse, jamais comme une erreur, et n’est
  jamais rejoué (`Operation::answers`).
- **Documentation du `paas.xml`** à jour de la plateforme 2.66.4 (aucune option
  changée).

## v2.66.3 — 2026-10-30

- **CLI `paas-apps` 2.66.3**, vérifiée contre l’API client **2.66.3** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.66.3 (aucune option
  changée).

## v2.66.2 — 2026-10-29

- **CLI `paas-apps` 2.66.2**, vérifiée contre l’API client **2.66.2** (437
  opérations, inchangées).
- **Build refusé au scan** : la ligne « Corrected revision published » nomme
  aussi la version du langage de la recette corrigée (`runtime_version`), quand
  l’API la donne.
- **Documentation du `paas.xml`** à jour de la plateforme 2.66.2 (aucune option
  changée).

## v2.66.1 — 2026-10-29

- **CLI `paas-apps` 2.66.1**, vérifiée contre l’API client **2.66.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.66.1 (aucune option
  changée).

## v2.66.0 — 2026-10-29

- **CLI `paas-apps` 2.66.0**, vérifiée contre l’API client **2.66.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.66.0 (aucune option
  changée).

## v2.65.1 — 2026-10-29

- **CLI `paas-apps` 2.65.1**, vérifiée contre l’API client **2.65.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.65.1 (aucune option
  changée).

## v2.65.0 — 2026-10-28

- **CLI `paas-apps` 2.65.0**, vérifiée contre l’API client **2.65.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.65.0 (aucune option
  changée).

## v2.64.0 — 2026-10-28

- **CLI `paas-apps` 2.64.0**, vérifiée contre l’API client **2.64.0** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.64.0 (aucune option
  changée).

## v2.63.1 — 2026-10-27

- **CLI `paas-apps` 2.63.1**, vérifiée contre l’API client **2.63.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.63.1 (aucune option
  changée).

## v2.63.0 — 2026-10-27

- **CLI `paas-apps` 2.63.0**, vérifiée contre l’API client **2.63.0** (437
  opérations, inchangées).
- **Origine par défaut fixée à la construction** : `PAAS_CONSOLE_URL`, posé à
  la compilation, donne la console que la CLI et le SDK utilisent sans session
  ni `--api-url` ; sans lui, celle de l’installation de référence.
- **Documentation du `paas.xml`** à jour de la plateforme 2.63.0 (aucune option
  changée).

## v2.62.2 — 2026-10-27

- **CLI `paas-apps` 2.62.2**, vérifiée contre l’API client **2.62.2** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.62.2 (aucune option
  changée).

## v2.62.1 — 2026-10-27

- **CLI `paas-apps` 2.62.1**, vérifiée contre l’API client **2.62.1** (437
  opérations, inchangées).
- **Documentation du `paas.xml`** à jour de la plateforme 2.62.1 (aucune option
  changée).

## v2.62.0 — 2026-10-27

- **CLI `paas-apps` 2.62.0**, vérifiée contre l’API client **2.62.0** (437
  opérations, inchangées).
- Ce que la plateforme 2.62.0 apporte à votre `paas.xml` :
  - en Python (recettes simple et fermée), un service de chaque réservation,
    jusqu’à huit : PostgreSQL ; MySQL ou MariaDB ; Redis ; et, réservés comme
    en Go, Node et PHP, Meilisearch, OpenSearch, RabbitMQ, un stockage S3 et un
    annuaire LDAP ; l’app reçoit l’URL, l’utilisateur, le mot de passe ou la
    clé et l’autorité de chacun, vérifié avant son démarrage, et
    `local_endpoint` ouvre un relais sur 127.0.0.1 pour chacun d’eux ;
  - en Python toujours, MySQL 8.4 aux côtés de MariaDB 11.8, et la taille du
    volume d’un service que la plateforme décrit : `services.<nom>.storage`
    `1Gi`, `2Gi`, `5Gi`, `10Gi` ou `20Gi`.
- **Documentation du `paas.xml`** à jour de la plateforme 2.62.0.

## v2.61.2 — 2026-10-26

- **CLI `paas-apps` 2.61.2**, vérifiée contre l’API client **2.61.2** (437
  opérations, inchangées).
- Ce que la plateforme 2.61.2 apporte à votre `paas.xml` :
  - en PHP, un service de chaque réservation, jusqu’à huit : PostgreSQL ;
    MySQL ou MariaDB ; Redis ; et, réservés comme en Go et Node, Meilisearch,
    OpenSearch, RabbitMQ, un stockage S3 et un annuaire LDAP ; l’app reçoit
    l’URL, l’utilisateur, le mot de passe ou la clé et l’autorité de chacun, et
    `local_endpoint` ouvre un relais sur 127.0.0.1 pour Redis et pour chacun
    d’eux ; en Go et Node, jusqu’à neuf services ;
  - la taille du volume d’un service que la plateforme décrit (Meilisearch,
    OpenSearch, RabbitMQ, S3, LDAP) : `services.<nom>.storage` `1Gi`, `2Gi`,
    `5Gi`, `10Gi` ou `20Gi` ;
  - PHP 8.4.27 : les recettes `php-8.4.27-apache-alpine-…` du catalogue
    `2026.10.26.php.26`, aux mêmes extensions ; passez `build.runtime_version`,
    `build.recipe` et `build.catalogue` à cette version : les recettes 8.4.26
    ne passent plus la politique CVE par défaut.
- **Documentation du `paas.xml`** à jour de la plateforme 2.61.2.

## v2.60.1 — 2026-10-26

- **CLI `paas-apps` 2.60.1**, vérifiée contre l’API client **2.60.1** (437
  opérations, inchangées).
- Ce que la plateforme 2.60.1 apporte à votre `paas.xml` :
  - PostGIS 3.6 pour le PostgreSQL 16 réservé, quel que soit le langage :
    `postgis` (et `postgis_topology`) dans `services.<nom>.extensions`, avec
    les autres extensions publiées ;
  - OpenSearch 3.9, RabbitMQ 4.4, un stockage S3 et un annuaire LDAP réservés
    pour une app Go ou Node : `services.<nom>.type` `opensearch`, `rabbitmq`,
    `s3` ou `ldap`, serveur dédié en TLS vérifié ; l’app reçoit l’URL,
    l’utilisateur, le mot de passe ou la clé et l’autorité du service, et
    `local_endpoint` ouvre un relais sur 127.0.0.1.
- **Documentation du `paas.xml`** à jour de la plateforme 2.60.1.

## v2.58.1 — 2026-10-25

- **CLI `paas-apps` 2.58.1**, vérifiée contre l’API client **2.58.1** (437
  opérations, inchangées).
- Ce que la plateforme 2.58.1 apporte à votre `paas.xml` :
  - Meilisearch 1.46, réservé pour une app Go ou Node (npm, pnpm) :
    `services.<nom>.type` `meilisearch`, serveur dédié en TLS vérifié ; l’app
    reçoit `MEILI_URL`, `MEILI_MASTER_KEY` et `MEILI_SSL_CA`, et
    `local_endpoint` ouvre un relais HTTP sur 127.0.0.1.
- **Documentation du `paas.xml`** à jour de la plateforme 2.58.1.

## v2.57.1 — 2026-10-25

- **CLI `paas-apps` 2.57.1**, vérifiée contre l’API client **2.57.1** (437
  opérations, inchangées).
- Ce que la plateforme 2.57.1 apporte à votre `paas.xml` :
  - une app dont les seuls processus sont des crons (Node ; Go avec les
    catalogues `2026.10.25.go.11` et `2026.10.25.go126.3`) est servie : sa
    release se lit `scheduled` dans `paas-apps releases list`, et
    `paas-apps run` lance son image ;
  - une exécution de cron en cours ne bloque plus la mise en service d’une app
    qui a aussi un web.
- **Documentation du `paas.xml`** à jour de la plateforme 2.57.1.

## v2.57.0 — 2026-10-25

- **CLI `paas-apps` 2.57.0**, vérifiée contre l’API client **2.57.0** (437
  opérations, inchangées).
- Ce que la plateforme 2.57.0 apporte à votre `paas.xml` :
  - en Go, une app sans processus web : un worker seul, sans port ni route,
    sondé par sa commande (`healthcheck` de type `exec`) ou par un port local
    (`tcp`), avec les catalogues `2026.10.25.go.11` et `2026.10.25.go126.3` ;
  - les recettes Go 1.27.3 (`go-1.27.3-*`) et Go 1.26.10 (`go-1.26.10-*`), dans
    ces mêmes catalogues ;
  - Ruby 3.4.11 dans les deux recettes Ruby (catalogues `2026.10.25.ruby.7`,
    `2026.10.25.ruby.8` et `2026.10.25.ruby.9`) : avec eux,
    `build.runtime_version` vaut `3.4.11` ;
  - un `paas.xml` qui nomme un catalogue Go ou Ruby antérieur garde sa
    recette, mais son image ne passe plus la politique CVE par défaut : passez
    aux catalogues du 25 octobre.
- **Documentation du `paas.xml`** à jour de la plateforme 2.57.0.

## v2.56.0 — 2026-10-25

- **CLI `paas-apps` 2.56.0**, vérifiée contre l’API client **2.56.0** (437
  opérations ; les processus d’une app décrivent désormais leur commande
  exacte, leurs réglages de cron et leur délai d’arrêt). Elle publie aussi la
  2.52.2, jamais publiée seule.
- Ce que la plateforme 2.56.0 apporte à votre `paas.xml` :
  - en Node, PHP et Go, des workers et des crons dans leurs propres pods, et un
    processus `release` joué avant chaque déploiement ; une app Node sans
    processus web ; des workers et des crons par intervalle dans le conteneur
    du web, pour toutes les recettes ;
  - un mot de passe demandé avant toute requête vers l’app
    (`edge.access.basic_auth_secret`) ;
  - les sous-modules Git déclarés (`source.gitlinks`), les dossiers laissés de
    côté (`source.ignore_directories`) et des arbres jusqu’à 100 000 fichiers ;
  - PHP : inventaires Composer 1, archives et correctifs Composer déclarés,
    chemins inscriptibles (`storage.writable`), adresses sans extension
    (`web.extensionless`) ;
  - PHP et Ruby : le frontal npm construit par la plateforme ; Ruby : les gems
    du `Gemfile.lock` installées hors réseau ;
  - l’installation par formulaires lit la cible et des valeurs de la page
    (jeton anti-CSRF) ; les comptes Ruby se créent par formulaire ;
  - un Dockerfile hors de la racine du dépôt, avec son contexte et son étape ;
    l’index d’un site statique (`build.static.index`) ;
  - les liens vers un volume (`storage.links`) en Node et Go.
- **Documentation du `paas.xml`** à jour de la plateforme 2.56.0.

## v2.52.2 — 2026-10-23

- **CLI `paas-apps` 2.52.2**, vérifiée contre l’API client **2.52.2** (437
  opérations ; contrat inchangé depuis la 2.51.2). Elle publie aussi la 2.51.3,
  jamais publiée seule.
- Ce que la plateforme 2.52 apporte à votre `paas.xml` :
  - jusqu’à trois services privés par app en PHP, Node et Go, un de chaque
    réservation : PostgreSQL 16 ; MySQL 8.4 ou MariaDB 11.8 ; Redis 7.4 ;
  - Redis et MariaDB pour les apps Node et Go ; PostgreSQL, MariaDB et Redis
    pour les apps PHP ;
  - toute liste des extensions de l’image PostgreSQL publiée, chacune à sa
    version ;
  - des bases MySQL et MariaDB nommées (`databases`) et le droit de créer des
    bases `app_*` (`privileges` : `CREATE_DATABASE`) ;
  - le réglage `log_bin_trust_function_creators` des bases MySQL et MariaDB ;
  - un service ajouté à une app déjà installée : l’app garde son installation.
- **Documentation du `paas.xml`** à jour de la plateforme 2.52.2.

## v2.51.3 — 2026-10-21

- **CLI `paas-apps` 2.51.3**, vérifiée contre l’API client **2.51.3** (437
  opérations ; contrat inchangé depuis la 2.51.2). Elle publie aussi la 2.51.2,
  jamais publiée seule.
- Ce que la plateforme 2.51.3 corrige pour vous, sans rien changer à votre
  `paas.xml` : la liste de vos applications ne lit plus les SBOM ni les
  journaux de tests de leurs builds, et la liste de vos applications supprimées
  est servie par pages : la réponse reste rapide quel que soit leur nombre.
- **Documentation du `paas.xml`** à jour de la plateforme 2.51.3.

## v2.51.2 — 2026-10-21

- **CLI `paas-apps` 2.51.2**, vérifiée contre l’API client **2.51.2** (437
  opérations).
- Ce que la plateforme 2.51.2 corrige pour vous, sans rien changer à votre
  `paas.xml` :
  - quand le scan refuse une image pour des paquets de sa recette, la révision
    corrigée qu’il propose est publiée après le catalogue de votre plan et sans
    faille CRITICAL ni HIGH au dernier rescan quotidien de son image : une
    révision devenue vulnérable n’est plus proposée ; de même pour les mises à
    jour de sécurité ;
  - l’acceptation d’une liste de dépendances
    (`POST /v1/apps/{app}/dependency-lists/{id}/accept`) accepte le nom de
    l’application, comme les autres routes des listes ;
  - en mode `manual`, un push ou une reconstruction d’un commit dont la liste
    est proposée rejoint cette proposition, sans seconde production ;
  - paquets Python construits depuis leur source : l’inventaire des
    bibliothèques intégrées nomme le paquet source de chacune, que le scan
    rapproche des avis de sécurité.
- **Documentation du `paas.xml`** à jour de la plateforme 2.51.2.

## v2.51.1 — 2026-10-20

- **CLI `paas-apps` 2.51.1**, vérifiée contre l’API client **2.51.1** (437
  opérations, chacune présente sur le serveur en service). Elle publie aussi
  ce que la plateforme 2.51.0 apporte.
- **Nouvelles commandes** `dependencies list`, `show`, `produce`, `accept` et
  `mode` (API 2.51.0) : les listes de dépendances que la plateforme produit
  pour une application dont la liste n’est pas exacte.
- Ce que la plateforme 2.51.0 change pour vous, dans le `paas.xml` :
  - **listes de dépendances produites par la plateforme** : npm sans
    `package-lock.json`, Python à plages ou sans empreintes (`requirements.txt`,
    `pyproject.toml`, `setup.cfg`), Composer sans `composer.lock` : au push, la
    plateforme résout la liste une fois, depuis le registre officiel, avec les
    empreintes, et l’écrit dans le Git de l’application (`paas/dependencies/`,
    provenance `paas/dependencies.json`) ; chaque build l’installe hors réseau ;
    elle ne change que sur votre demande (`dependencies produce`) ;
  - un `yarn.lock` (frontend Yarn 1 d’un build Go) dont des entrées sont hors
    de leur plage est réparé de même, une fois ; votre `yarn.lock` n’est pas
    modifié ;
  - **recette Python simple** raccordée au `paas.xml` : `build.python`,
    `build.env`, `build.steps`, cycle de vie, comptes, PostgreSQL 16 et
    Redis 7.4, paquets sans roue construits depuis leur source
    (`build.python.source_builds`), montages persistants ;
  - `build.node.manifest` : un `package.json` gardé sous la racine.
- Ce que la plateforme 2.51.1 corrige : les listes npm et Yarn sont produites
  en service ; les constructions Python depuis la source passent le build ;
  une reconstruction d’un commit dont la liste est à produire la fait produire.
- **CLI** : un build en échec à sa préparation se lit « failed » (il se lisait
  « succeeded »).
- **Documentation du `paas.xml`** à jour de la plateforme 2.51.1.

## v2.50.1 — 2026-10-19

- **CLI `paas-apps` 2.50.1**, vérifiée contre l’API client **2.50.1** (433
  opérations ; contrat inchangé depuis la 2.49.4). Elle publie aussi la 2.50.0
  et les versions qu’elle portait, jamais publiées seules.
- Ce que la plateforme 2.50.1 corrige pour vous, sans rien changer à votre
  `paas.xml` :
  - une réponse passagère d’un registre, d’une forge ou du proxy des modules Go
    (429, 500, 502, 503, 504) ou une coupure ne fait plus échouer un build : la
    préparation retente depuis zéro, trois essais au plus, après 2 puis 4
    secondes (paquets npm, Yarn classique et berry, archives Git, archive d’un
    site, PyPI, modules Go, pnpm) ; toute autre réponse est refusée au premier
    essai, et le refus nomme la cause et le nombre d’essais ;
  - une indisponibilité qui dure n’est plus imputée à votre déclaration :
    `ENV_STATIC_ARCHIVE_UNAVAILABLE`, `ENV_GO_GENERATOR_ACQUISITION_UNAVAILABLE`.
- **Documentation du `paas.xml`** à jour de la plateforme 2.50.1 (règles des
  codes de refus).

## v2.50.0 — 2026-10-19

- **CLI `paas-apps` 2.50.0**, vérifiée contre l’API client **2.50.0** (433
  opérations, chacune présente sur le serveur en service ; contrat inchangé
  depuis la 2.49.4). Elle publie aussi la 2.49.7, la 2.49.5, la 2.49.4 et la
  2.48.1, jamais publiées seules.
- Ce que la plateforme 2.50.0 change pour vous, dans le `paas.xml`, sans
  nouvelle commande :
  - **Yarn berry** (3 et 4) : une app Node servie par Yarn berry (recette
    `node-24.20.0-yarn-berry-v1`) et le frontend Yarn berry d’un build Go,
    installés hors ligne par le Yarn que publie la plateforme ;
  - **distribution Node installée** : `build.node.dependency_mode` =
    `installed-git-v1` sert tel quel un arbre qui livre son `node_modules` de
    production, vérifié contre son inventaire, sans installation ni build ;
  - **build Node** : `build.resources.node_heap_mb`, `build.env`,
    `build.steps`, `build.node.projects`, site produit par un build Yarn,
    `build.node.runtime_dependencies` (dépendances de développement chargées
    au lancement) ;
  - **verrous** : `package-lock.json` version 1, archives Git de GitLab et
    Codeberg, dépendances `file:` et `devEngines.runtime` en pnpm ; Go 1.26.9
    pour les modules qui refusent Go 1.27 ;
  - **corrections** : boîte IMAP privée (image du moteur reconstruite),
    modules natifs Node (bibliothèques de l’image d’exécution), refus de plan
    qui nomment le fichier en cause.
- **Documentation du `paas.xml`** à jour de la plateforme 2.50.0 (colonne
  Yarn berry).

## v2.49.7 — 2026-10-19

- **CLI `paas-apps` 2.49.7**, vérifiée contre l’API client **2.49.7** (433
  opérations, chacune présente sur le serveur en service ; contrat inchangé
  depuis la 2.49.4). Elle publie aussi la 2.49.5 et la 2.49.4, jamais
  publiées seules :
  - `paas-apps builds list` et `builds info` : un build en cours se lit
    `running (<étape>)`, ou `running (before <étape>)` pendant la préparation
    de la recette, au lieu de `pending (…)` ;
  - ce que la plateforme 2.49.6 et 2.49.7 change pour vous, sans nouvelle
    commande :
    - une application supprimée est effacée jusqu’à ses builds, avant les
      lignes de leurs tâches ; une étape de l’effacement déjà faite est
      rejouée s’il reste quelque chose de son périmètre ;
    - une base PostgreSQL reprise telle quelle garde seule l’exception de son
      volume : celui d’une base réservée sans sa réservation est refusé.
- **Exemples** : trois logiciels de plus, dans trois autres langages, chacun
  avec sa recette (N1), ses processus et volumes (N0) et ses services (N2) :
  [etherpad](exemples/etherpad/) (Node, PostgreSQL), [discourse](exemples/discourse/)
  (Ruby, PostgreSQL, Redis, SMTP), [erpnext](exemples/erpnext/) (Python, MariaDB,
  Redis).
- **Documentation du `paas.xml`** à jour de la plateforme 2.49.7.

## v2.49.5 — 2026-10-18

- **CLI `paas-apps` 2.49.5**, vérifiée contre l’API client **2.49.5** (433
  opérations, chacune présente sur le serveur en service ; contrat inchangé
  depuis la 2.49.4). Elle publie aussi la 2.49.4, jamais publiée seule. Ce que
  la plateforme 2.49.5 change pour vous, sans nouvelle commande :
  - une base PostgreSQL créée par l’API des addons, reprise telle quelle
    quand le `paas.xml` déclare PostgreSQL, est admise au déploiement avec son
    volume de données ; la 2.49.4 la refusait
    (`N0_POSTGRES_CLAIM_FOREIGN_OWNER`, imputé à la plateforme). Un nouveau
    push de l’application la déploie, sur la même base et les mêmes données.
- **Documentation du `paas.xml`** à jour de la plateforme 2.49.5.

## v2.49.4 — 2026-10-18

- **CLI `paas-apps` 2.49.4**, vérifiée contre l’API client **2.49.4** (433
  opérations, chacune présente sur le serveur en service). Elle publie aussi la
  2.49.0 à la 2.49.3 de la plateforme, jamais publiées seules :
  - `paas-apps apps security-updates <app> --method commit|branch` : en mode
    automatique, comment la révision corrigée arrive dans l’application
    (`commit`, par défaut : intégrée à sa branche ; `branch` : servie depuis la
    branche de la plateforme, la sienne intacte). Une méthode seule garde le
    mode. La commande affiche les options que la plateforme offre à
    l’application (chaque mode et méthode, sa valeur par défaut, s’il lui est
    ouvert, ce qu’il fait) ; le contrat gagne `method` dans le corps du `PUT` ;
  - ce que la plateforme 2.49 change pour vous, sans nouvelle commande :
    - une application supprimée reste restaurable pendant le délai de la
      corbeille, que la suppression annonce et inscrit (`retention_until`) ;
      ce délai passé, la plateforme efface tout ce qu’elle laisse (processus,
      routage, services, volumes, images, dépôt Git, fiche), et en garde les
      traces (audit, journal de la purge, usage facturé) ;
    - une application qui a une base PostgreSQL créée par l’API des addons et
      qui déclare PostgreSQL dans son `paas.xml` la garde, reprise telle
      quelle avec ses données (`N2_LEGACY_POSTGRES_ADOPTION_SHAPE_UNSUPPORTED`
      pour une base à plusieurs instances) ;
    - une release réhabilitée (prête et stable après un premier verdict
      `crashloop`) ne montre plus son échec ;
    - une suppression et une restauration nomment qui les a demandées.
- **Documentation du `paas.xml`** à jour de la plateforme 2.49.4.

## v2.48.1 — 2026-10-18

- **CLI `paas-apps` 2.48.1**, vérifiée contre l'API client **2.48.1** (433
  opérations, chacune présente sur le serveur en service ; contrat inchangé
  depuis la 2.48.0). Ce que la plateforme 2.48.1 change pour vous, sans
  nouvelle commande :
  - un nom d'application refusé à la création : le message porte le nom
    proposé (`nom proposé : « … »`), que `paas-apps` affiche ;
  - une release qui attend vos valeurs (`awaiting_secrets`) a un
    `rollout_status` `pending` (`progressing` en 2.48.0) ; reprise après la
    dernière valeur fournie, elle ne garde plus l'erreur
    `secrets_not_provided` ;
  - des refus de plan qui disent quoi changer : la recette à déclarer telle
    que le catalogue la publie, chaque écart d'une variante Go, ce qu'un
    contrôle d'installation déclaré a obtenu ; un refus causé par un manque
    publié de la plateforme est imputé à la plateforme.
- **Documentation du `paas.xml`** publiée avec la CLI : `PAASXML-REFERENCE.md` (toutes les clés, leur statut
  mesuré recette par recette, l'index des codes de refus), `PAASXML-GUIDE.md`, `PAASXML-FEATURES.md` et
  `PAASXML-SECURITE.md`, à jour de la plateforme 2.48.1.

## v2.48.0 — 2026-10-18

- **CLI `paas-apps` 2.48.0**, vérifiée contre l'API client **2.48.0** (433
  opérations, chacune présente sur le serveur en service). Elle publie aussi
  tout le contenu de la 2.47.0 ci-dessous, jamais publiée seule :
  - `secrets provided` et `secrets provide NOM` : les valeurs que vous
    fournissez à une application (`secrets.<NOM>.provide` dans son
    `paas.xml`). Sa release, construite, testée, scannée et signée, les
    attend toutes (état `awaiting_secrets`) ; `secrets provide` lit la valeur
    dans un fichier (`--value-file`) ou sur l'entrée standard (saisie sans
    écho au clavier), jamais en argument, l'envoie dans le corps de la
    requête, et la release repart sans nouveau push ;
  - `ps` : les processus d'une application et les pods de sa release
    courante ; un pod d'une release remplacée encore vivant est marqué
    `(superseded)` ; les redémarrages comptés sont ceux de la release
    courante ; l'état suit les répliques prêtes (`scaled-zero`, `running`,
    `degraded`, `not-ready`) ;
  - qui doit agir : l'imputation affichée est celle du verdict, enregistrée
    avec lui et la version de ses règles ; quand les règles du jour décident
    autrement, une ligne `now` le dit à côté, et la marche à suivre suit
    cette lecture. `apps list` et `apps info` (nouvelle ligne `failure`)
    donnent la même imputation, et sa reclassification une fois datée par la
    plateforme ;
  - releases qui attendent : une release appliquée à 0 réplique
    (`scaled-zero`) est celle de l'application, servie par
    `paas scale web 1` ; une release `awaiting_secrets` attend vos valeurs.
    `releases list` et `releases info` le disent.
- **SDK et contrat** : `list_provided_secrets`, `provide_secret` (la valeur
  est un `Secret`, jamais affichée ni tracée) ; `App.current_release` (la
  release servie) ; `PodRef.release_id` et `current` ; `AppAddon.last_error` ;
  `Responsibility.rules` et `decided_at` ; `PaasError.reclassification` et
  `reviewed_rules` ; code `secrets_not_provided` ; raisons de rollout
  `not_created` et `not_started`, et la cause que le journal établit
  (`details.runtime_gap`).

## v2.47.0 — 2026-10-18

- **CLI `paas-apps`** pour Linux x86_64 et ARM64. Sa version est celle de la
  plateforme qu'elle sert : vérifiée contre l'API client **2.47.0** (431
  opérations, chacune présente sur le serveur en service) :
  - `paas-apps api` donne accès à toutes les opérations de l'API client ;
  - commandes métier pour la session (dont la connexion dans le navigateur),
    les applications, les builds et les releases ;
  - diagnostic complet d'un build ou d'un déploiement en échec
    (`paas.error.v1`), avec **qui doit agir** : `Cust` quand le `paas.xml` ou
    le dépôt se corrige, `Paas` quand la plateforme ne sait pas encore le
    faire (la capacité qui lui manque est nommée) ou quand un incident
    passager l'a arrêtée (la reconstruction du même commit suffit) ; la marche
    à suivre s'accorde avec qui doit agir ; rapport CVE (`builds cve`) et
    tests (`builds test`) d'un build ; quand les failles qui bloquent une
    image sont dans sa base et que la plateforme en a publié une révision
    corrigée, le diagnostic la nomme ;
  - chaque diagnostic d'un plan refusé commence par qui doit agir (colonne
    `WHO` : `Cust` ou `Paas`) ;
  - `apps list` montre, pour chaque application en échec, qui doit agir et
    le code de l'échec (colonne `FAILURE`) ;
  - `apps security-updates` : ce que fait une application quand la plateforme
    publie une révision corrigée de la base de son image, une alerte qui nomme
    les failles et la révision (`manual`) ou une mise à jour commitée dans son
    dépôt, construite et déployée par la plateforme (`automatic`), et
    l'historique de ces mises à jour ;
  - `builds bases` : les bases qu'un Dockerfile peut prendre en `FROM`, leur
    rôle et leur recette, avec le dernier rescan quotidien de chaque image
    publiée.
- **SDK et contrat** : une méthode par opération de l'API client, dont les
  mises à jour de sécurité (`get_security_updates`,
  `set_security_updates_mode`) et les bases admises (`list_build_bases`) ;
  `paas.error.v1` porte `responsibility.transient` ; le rapport CVE d'un build
  porte les secrets détectés dans l'image, sans leur valeur.
- **Documentation** : guide de la CLI, guide et référence de l'API, contrat
  OpenAPI, skills pour agents IA (`paas-cli`, `paas-api`). Le README dit ce
  que la plateforme construit : un `paas.xml`, ou un `Dockerfile` avec un
  `paas.toml` qui déclare la commande de test, à ses conditions.
- **`exemples/`** : dix logiciels à installer en une commande par leur
  `paas.xml` (`push.sh`) et à retirer (`clean.up`), avec trois politiques CVE
  en exemple : par défaut, liste d'exceptions, contrôle désactivé.
- **README** : la voie Dockerfile de la plateforme — `runtime` `dockerfile`
  dans `paas.xml`, bases admises listées par `paas-apps builds bases`
  (outillage et images des recettes publiées), `pip` à empreintes.
