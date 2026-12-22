# TP 30 : Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

Ce TP automatise la récupération d'un projet Spring Boot depuis GitHub, sa compilation et ses tests Maven, la construction de son image Docker et le lancement d'un conteneur. Le webhook GitHub et ngrok permettent ensuite de déclencher le pipeline à chaque push.

Le projet Java et son Dockerfile proviennent du dépôt fourni dans le sujet : [lachgar/jenkins](https://github.com/lachgar/jenkins). Ils sont conservés dans `POV-JAVA/`.

## Résultats vérifiés

| Vérification | Résultat |
| --- | --- |
| Construction locale `mvn clean install` | **BUILD SUCCESS** |
| Test Spring Boot | **1 test, 0 échec, 0 erreur** |
| Construction Maven dans Jenkins | **SUCCESS**, job `TP30-validation-Maven`, build **#2** |
| Application locale, port 8282 | **HTTP 200** sur `/`, `/user` et `/presentation` |
| Serveur Jenkins | Installé et accessible sur `http://127.0.0.1:8080` avec authentification |
| Pipeline Jenkins Windows | **SUCCESS**, job `TP30-Pipeline-CI-CD`, build **#2**, quatre étapes réussies |
| Image et conteneur Docker | Image `lachgar/pos` construite ; `test-pos` actif sur **8585 → 8282** |
| ngrok | Tunnel HTTPS actif vers Jenkins sur le port 8080 |
| Webhook GitHub | Événement push livré avec **HTTP 200**, build automatique **#3 SUCCESS** |

Le QCM est réservé à l'étudiant. Aucune réponse n'a été fournie ou soumise.

## 1. Installation de Jenkins et configuration Maven

Jenkins est exécuté sous Windows à partir du WAR officiel, avec un dossier de données local distinct du dépôt. Le téléchargement du WAR a été vérifié avec le SHA-256 publié par Jenkins. L'accès au tableau de bord exige une connexion ; les identifiants restent hors de GitHub.

![Tableau de bord Jenkins](docs/images/jenkins-dashboard.png)

**Figure 1 — Première connexion réelle au tableau de bord Jenkins 2.541.3.** Cette capture a été prise après installation et authentification, avant la création des jobs.

Dans **Manage Jenkins → Tools**, l'installation Maven est nommée `maven`, comme dans le script du sujet. La machine dispose déjà de Maven 3.9.16 et Java 17 : le pipeline utilise cette installation locale. Les plugins Pipeline, Git, Maven, GitHub Integration et Stage View complètent la configuration.

## 2. Compilation et tests du projet original

La commande `mvn clean install` a été exécutée dans `POV-JAVA`. Elle compile le projet, lance le test de chargement du contexte Spring et produit `Point-of-sale-0.0.1-SNAPSHOT.jar`.

Le même build a ensuite été exécuté par un job Jenkins Windows de validation.

![Exécution Maven réussie dans Jenkins](docs/images/jenkins-maven-success.png)

**Figure 2 — Sortie réelle de la console Jenkins, build #2.** La fin de `mvn clean install` affiche `BUILD SUCCESS`, puis Jenkins confirme `Finished: SUCCESS`. Il s'agit de la sortie d'exécution, pas d'une capture du code.

Le premier essai Jenkins a rencontré un verrou Windows : le JAR était utilisé par l'application démarrée localement. L'arrêt de cette application temporaire a libéré le fichier ; le build suivant a réussi.

Les preuves détaillées sont disponibles dans [le journal Maven local](docs/logs/maven-build.log) et [la console Jenkins](docs/logs/jenkins-maven-success.txt).

## 3. Vérification de l'application

Le JAR a été lancé sur le port 8282. Les trois routes originales ont répondu avec le statut HTTP 200 :

| Route | Réponse observée |
| --- | --- |
| `/` | `Hello from spring boot application :)` |
| `/user` | `Users` |
| `/presentation` | `presentation` |

![Application Spring Boot exécutée localement](docs/images/application-locale.png)

**Figure 3 — Réponse réelle de l'application sur `http://localhost:8282/`.** Cette vérification concerne l'exécution locale du JAR, avant le déploiement Docker.

Voir également [les contrôles HTTP](docs/logs/http-local.txt) et [le journal de démarrage](docs/logs/application-local.txt).

## 4. Pipeline Jenkins du sujet

Le fichier [Jenkinsfile](Jenkinsfile) reprend les quatre étapes du TP : **Git Clone → Build → Create Docker Image → Run**.

Les adaptations correspondent à cette réalisation :

- URL du dépôt personnel et branche `main`.
- Exécution de Maven et du build Docker dans le sous-dossier `POV-JAVA`.
- Installation Maven nommée `maven`.
- Déclencheur déclaratif `githubPush()`.
- Nettoyage du conteneur `test-pos` avant son remplacement, conformément à la remarque du sujet sur les exécutions suivantes.

Les commandes de construction et de lancement restent celles du TP : `mvn clean install`, `docker build -t lachgar/pos .` et `docker run --name test-pos -d -p 8585:8282 lachgar/pos`.

Pour recréer le job, choisir **Pipeline**, activer **GitHub hook trigger for GITScm polling** et utiliser le contenu du `Jenkinsfile`. Avec **Pipeline script from SCM**, sélectionner ce dépôt, la branche `main` et le chemin `Jenkinsfile`.

## Déploiement Docker réellement exécuté

![Quatre étapes réussies dans Jenkins](docs/images/pipeline-stage-view.png)

**Figure 4 — Stage View du pipeline, build #2.** Git Clone, Build, Create Docker Image et Run sont tous terminés en vert. Le build #1 visible dans l'historique avait échoué pendant la configuration initiale de l'outil Git ; cette configuration a été corrigée avant le build #2.

![Sortie réelle du lancement Docker](docs/images/pipeline-console-success.png)

**Figure 5 — Console réelle du pipeline.** Jenkins exécute `docker run --name test-pos -d -p 8585:8282 lachgar/pos`, reçoit l'identifiant du conteneur et termine avec `Finished: SUCCESS`.

![Application déployée dans Docker](docs/images/application-docker.png)

**Figure 6 — Réponse réelle sur `http://localhost:8585/`.** L'application est cette fois servie par le conteneur Docker. Les routes `/`, `/user` et `/presentation` ont toutes renvoyé HTTP 200 après le déploiement.

Les preuves complètes sont dans [la console du pipeline](docs/logs/jenkins-pipeline-success.txt), [les états des étapes](docs/logs/jenkins-stages.json), [l'état du conteneur](docs/logs/docker-container.txt), [le journal de l'application Docker](docs/logs/docker-application.txt) et [les vérifications HTTP du déploiement](docs/logs/http-docker.txt).

L'image de base est exactement l'image officielle `eclipse-temurin:17-jre`, manifeste Linux amd64 `sha256:5c37b05de9a9177596fcd28dd6ab5d6e68ae5fa5e7f19b0f31b3d3dec9839c6c`. Les téléchargements Docker classiques étant très lents, les mêmes couches ont été téléchargées avec reprise, vérifiées par leurs digests puis importées dans Docker. Le Dockerfile original n'a pas été modifié.

Les 84 plugins et dépendances Jenkins installés sont répertoriés dans [la liste des versions](docs/logs/jenkins-plugins.txt).

## 5. ngrok et webhook GitHub : test complet réussi

La CLI ngrok est authentifiée avec le compte personnel de l'étudiant. Son authtoken est conservé uniquement dans une configuration locale privée, hors du dépôt.

Le tunnel HTTPS redirige vers Jenkins sur `http://localhost:8080`. Le webhook du dépôt est actif, utilise `application/json`, valide TLS et écoute uniquement l'événement `push`. Son Payload URL se termine par `/github-webhook/`. L'URL publiée de Jenkins a également été configurée.

![Livraison du webhook via ngrok](docs/images/ngrok-webhook-200.png)

**Figure 7 — Trafic réel reçu par ngrok.** Les appels `POST /github-webhook/` correspondant au ping initial puis au push ont reçu `200 OK`.

Pour le test demandé dans le sujet, le contrôleur a été modifié pour retourner `Hello from New Test :)`. Le commit `cee024b3669a84a36431f60efe78ad207184f14c` a ensuite été poussé sur la branche `main`.

![Démarrage automatique par GitHub](docs/images/webhook-build-start.png)

**Figure 8 — Début de la console du build #3.** Jenkins indique `Started by GitHub push by hamza-rafik`. Ce build a été déclenché automatiquement par le webhook.

![Réussite du build automatique](docs/images/webhook-build-success.png)

**Figure 9 — Fin de la même exécution #3.** Le pipeline remplace le conteneur, déploie la nouvelle image et termine avec `Finished: SUCCESS`.

![Nouvelle réponse après le push](docs/images/application-after-webhook.png)

**Figure 10 — Résultat réel du déploiement automatique.** L'application sur `http://localhost:8585/` répond avec `Hello from New Test :)` et le statut HTTP 200.

Les preuves sont disponibles dans [les livraisons GitHub](docs/logs/github-webhook-deliveries.json), [les informations du build automatique](docs/logs/jenkins-webhook-build.json), [sa console complète](docs/logs/jenkins-webhook-success.txt) et [le contrôle HTTP final](docs/logs/http-after-webhook.txt).

La chaîne complète est vérifiée : **push GitHub → webhook HTTP 200 → tunnel ngrok → Jenkins → Maven et tests → image Docker → conteneur mis à jour**.

Pour reproduire cette étape, démarrer Jenkins et le moteur Docker, authentifier ngrok localement puis lancer `ngrok http 8080`. Configurer l'URL HTTPS obtenue suivie de `/github-webhook/` dans les webhooks du dépôt, avec `application/json`, uniquement `push` et Active. Garder Jenkins et ngrok démarrés pendant les tests ; si l'URL du tunnel change, mettre à jour le webhook.
